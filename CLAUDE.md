# CLAUDE.md — spatie-medialibrary-webp-downloader

This file provides guidance to Claude Code (claude.ai/code) when working with this repository.

## Overview

Drop-in WebP-converting `Downloader` for `spatie/laravel-medialibrary`. Implements Spatie's `Downloader` interface; users wire it up by replacing `media-library.media_downloader` in their app config. Ships an auto-discovered `WebpDownloaderServiceProvider` whose only job is to fix `file_name` extensions on Media rows produced through this downloader.

- **Package name:** `x-laravel/spatie-medialibrary-webp-downloader` — **Namespace:** `XLaravel\Spatie\MediaLibrary\WebpDownloader`
- PHP `^8.3`, Laravel (illuminate) `^12.0|^13.0`
- Runtime: `spatie/laravel-medialibrary ^11.0|^12.0`, `spatie/image ^3.0` (already a transitive dep of media-library)
- Dev: Orchestra Testbench `^10.0|^11.0`, PHPUnit `^11.0|^12.0`

## Running Tests

```bash
# Build once per PHP version
DOCKER_BUILDKIT=0 docker compose --profile php83 build

# Run all tests
docker compose --profile php83 up   # PHP 8.3
docker compose --profile php84 up   # PHP 8.4
docker compose --profile php85 up   # PHP 8.5

# Run a single test class or method
docker compose --profile php83 run --rm php83 vendor/bin/phpunit --filter WebpDownloaderTest
docker compose --profile php83 run --rm php83 vendor/bin/phpunit --filter test_jpeg_url_is_converted_to_webp
```

Tests do not need a database. The `gd` PHP extension is baked into the Docker images so Intervention Image works out of the box. CI runs PHP 8.3–8.5 via `.github/workflows/tests.yml`.

## Source Files (`src/`)

| File | Responsibility |
|------|----------------|
| `WebpDownloader.php` | Extends Spatie's `DefaultDownloader`. Inherits the SSL + User-Agent stream context, calls `parent::getTempFile()`, then converts the temp file to WebP via `Spatie\Image\Image`. The driver (`gd` / `imagick` / `vips`) is read from `media-library.image_driver` and passed to `Image::useImageDriver()`. Non-image MIME types and entries in `skipMimes` pass through untouched. |
| `WebpDownloaderServiceProvider.php` | Auto-discovered. Listens for Spatie's `MediaHasBeenAddedEvent` — fired by `Filesystem::add()` *after* the source bytes land on disk. Earlier we listened to the model's `creating` event, but that only mutates `Media::file_name` in the DB; Spatie's `FileAdder::processMediaItem` then calls `filesystem->add($pathToFile, $media, $fileAdder->fileName)` and uses **`FileAdder::$fileName`** (URL basename, e.g. `photo.jpg`) for the on-disk name, leaving the row pointing at `.webp` while the file sits at `.jpg` → 404. The listener now renames the disk file to `.webp` *and* updates `file_name` via `saveQuietly()`, in lock-step. Same three guards as before: (a) configured `media_downloader` is `WebpDownloader` (or a subclass), (b) `mime_type === 'image/webp'`, (c) current name does not already end with `.webp` (case-insensitive). Idempotent — a re-fired event finds the source missing and the DB column already `.webp`, so the rename is skipped and the row save is a no-op. Also wires `media-library:webp-convert` via `commands()` inside a `runningInConsole()` guard. |
| `ConversionResult.php` | Final readonly value object returned by `MediaWebpConverter::convert()` — carries `status` (`converted`/`skipped`) plus `oldSize`/`newSize` so callers can roll up byte-savings totals without re-statting the disk. Static factories `skipped()` and `converted($old, $new)` cover the only two construction paths. |
| `MediaWebpConverter.php` | Service that owns the per-Media conversion algorithm. `convert(Media $media, bool $dryRun)` returns a `ConversionResult`. Reads the source through `Storage::disk($media->disk)` at `$media->getPathRelativeToRoot()` (so `custom_path_generators` are honoured), skips entries that are already WebP / non-image / on the WebpDownloader's `skipMimes` list, then re-encodes via `Spatie\Image\Image` using the image driver from `media-library.image_driver` and the quality read from the container-bound `WebpDownloader` instance. Writes the new `.webp` file, deletes the old, updates `file_name`/`mime_type`/`size` and calls `saveQuietly()` to skip Eloquent events (no `MediaHasBeenAddedEvent` fires here either — that one comes from `Filesystem::add`, not from saves). Used by both the Artisan command (sync mode) and the queue job. |
| `Jobs/ConvertMediaToWebpJob.php` | Queueable job. Constructor takes only `int $mediaId` (not the model) so serialisation is trivial and immune to custom Media model issues. `handle(MediaWebpConverter)` resolves the configured Media model via `config('media-library.media_model')->find($id)`, returns silently if the row was deleted between dispatch and execution, otherwise delegates to the converter. Idempotent — re-running a job on already-converted media simply hits the `image/webp` skip guard inside the converter. |
| `Console/ConvertExistingMediaToWebpCommand.php` | Artisan command `media-library:webp-convert`. `buildQuery()` walks the configured Media model in `chunkById()` batches, optionally filtered by `--collection`, `--model`, `--since`, `--id-from`, and `--id-to` (range flags are designed for parallel/sharded migrations — two terminals can split id ranges and dispatch independently). In sync mode delegates to `MediaWebpConverter`; with `--queue` dispatches one `ConvertMediaToWebpJob` per row (honouring `--queue-connection` and `--queue-name`). Surfaces a per-row `try/catch` and prints a sync- or queue-mode summary table at the end. Sync mode also prints total byte savings via `Number::fileSize()` and reminds the operator to run `media-library:regenerate`; queue mode reminds them to monitor workers and run regenerate after the queue drains. Supports `--dry-run` in both modes — dry-run-in-queue just reports what would be queued without dispatching. |

## Test Structure (`tests/`)

| Path | Purpose |
|------|---------|
| `TestCase.php` | Bare Orchestra Testbench base. No providers loaded — the plugin has none. |
| `Fixtures/` | Sample `.jpg`, `.png`, `.gif`, `.svg`, `.pdf` files served by a local fixture HTTP responder used by the tests. |
| `Feature/WebpDownloaderTest.php` | Asserts: JPEG → WebP, PNG → WebP, GIF passes through, SVG passes through, PDF passes through, custom quality respected, original temp file cleaned up. |

## Wiring (How Spatie Picks This Up)

Spatie resolves the downloader via `app(config('media-library.media_downloader'))`. As long as the user sets `'media_downloader' => WebpDownloader::class`, Laravel's container builds it. Constructor parameters auto-resolve:

- `int $quality = 85`, `array $skipMimes = ['image/svg+xml', 'image/gif']` — defaults

The image driver is **not** a constructor argument. `convertToWebp()` calls `Image::useImageDriver(config('media-library.image_driver', 'gd'))` so users flip GD ↔ Imagick ↔ Vips by editing the same config they already have.

Constructor-level overrides (custom quality, custom skipMimes) happen in the consuming application via `app->bind(WebpDownloader::class, ...)`. The README documents this pattern. The bundled `WebpDownloaderServiceProvider` only handles the file_name correction listener — it does not bind the downloader itself, because the user is the one who decides whether to enable it via `config/media-library.php`.

## Key Design Decisions

**Inherit, don't reimplement.** `WebpDownloader extends DefaultDownloader` so any future change Spatie makes to the download logic (SSL config, headers, retries) is inherited automatically. We only override `getTempFile()` to add a post-processing step.

**Reuse Spatie's `image_driver` config.** Spatie already exposes `media-library.image_driver` (`gd` | `imagick` | `vips`) for its own conversion pipeline. WebpDownloader reads the same key, so the operator picks the driver in one place. No custom env var, no plugin-specific config file.

**Use `spatie/image`, not Intervention.** `spatie/laravel-medialibrary` already pulls `spatie/image` as a transitive dep — it is the same library media-library uses for its own conversions. Reusing it means: zero new dependencies, identical driver enum (`gd|imagick|vips`), and behaviour that matches the rest of the media-library pipeline.

**Crash-safe write ordering in `MediaWebpConverter::writeWebp()`.** The three side-effects fire in order `put(new) → saveQuietly(DB) → delete(old)`, with `buildWebpPath()` guaranteeing the target path never equals the source. A crash between any two steps leaves only orphan bytes on disk — never a DB row pointing at a deleted file. The intermediate `pathinfo()` based path construction also fixes a `preg_replace` bug where extensionless paths (e.g. `42/photo`) collapsed to themselves, which would have overwritten the source in place mid-encode.

**MIME sniff over URL extension.** `mime_content_type()` runs against the downloaded bytes — query strings and CDN URLs without extensions still classify correctly.

**Animated GIFs skipped by default.** Intervention Image v3's GD driver flattens GIFs to a single frame. Imagick handles them but is not required. Users who want animated WebP output can drop GIF from the `skipMimes` array and ensure Imagick is installed.

**SVG always skipped.** Vector → raster is never the right call here; let it through unchanged.

**Already-WebP passthrough.** If the source URL already returns WebP, we short-circuit before re-encoding.

**Temp file hygiene.** When conversion runs, the original temp file is `unlink()`-ed before returning the new path — Spatie only cleans up the path it receives.

**No service provider.** The user's request: nothing in `extra.laravel.providers`, no auto-discovery side effects, no migrations, no config publish. Configuration lives entirely in the user's `config/media-library.php` and (optionally) their own bindings.

## Git Commits

Never create a commit unless the user explicitly requests it.