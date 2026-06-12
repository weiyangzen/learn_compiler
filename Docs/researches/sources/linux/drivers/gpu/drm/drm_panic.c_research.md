# Research: sources/linux/drivers/gpu/drm/drm_panic.c

## Purpose

This file implements the DRM panic screen handler. It registers eligible DRM planes as `kmsg_dumper` backends and, when a kernel panic occurs, draws a best-effort panic screen directly into a scanout buffer. It supports a simple user-facing message, recent kernel messages, and optionally a QR-code representation of panic logs.

## Important APIs/Data Structures

Public DRM APIs are `drm_panic_is_enabled()`, `drm_panic_register()`, `drm_panic_unregister()`, `drm_panic_init()`, and `drm_panic_exit()`. Eligible planes are those whose `plane->helper_private` provides `get_scanout_buffer`; optional `panic_flush` is called after drawing.

The local drawing model uses `struct drm_scanout_buffer`, `struct drm_rect`, `struct drm_panic_line`, kernel font descriptors, DRM draw helpers, and the plane-embedded `struct kmsg_dumper kmsg_panic`. The selected display mode is controlled by the `panic_screen` module parameter mapped to `kmsg`, `user`, or `qr_code` when QR support is enabled.

QR mode uses preallocated `qrbuf1`, `qrbuf2`, and zlib workspace, plus the Rust-exported functions `drm_panic_qr_generate()` and `drm_panic_qr_max_data_size()` declared through headers.

## Control Flow

Initialization in `drm_panic_init()` parses `CONFIG_DRM_PANIC_SCREEN` into an internal type, falls back to the user message on invalid configuration, and preallocates QR buffers when QR code support is enabled. `drm_panic_exit()` frees QR resources.

Registration scans all planes on a DRM device. For each plane with `get_scanout_buffer`, it initializes the plane's `kmsg_panic` dumper with `drm_panic()` and `KMSG_DUMP_PANIC`, registers it with `kmsg_dump_register()`, and optionally creates debugfs trigger files under `CONFIG_DRM_PANIC_DEBUG`. Unregister reverses this by unregistering matching dumpers.

The panic callback `drm_panic()` only draws for `KMSG_DUMP_PANIC`. It resolves the plane from the dumper, then `draw_panic_plane()` tries a panic-safe DRM lock, asks the driver for a scanout buffer, validates the format and writable backing, sets the panic description line, dispatches to the selected screen renderer, calls optional `panic_flush`, clears the description, and unlocks.

Drawing supports three destination paths: a plane-specific `set_pixel()` callback, an array of pages mapped with `kmap_local_page_try_from_panic()`, or a linear `iosys_map`. Text and logo rendering convert monochrome font/logo data through `drm_panic_blit()`. Fill operations use `drm_panic_fill()`. Special cases handle 24-bit pixels that cross page boundaries.

The user screen fills the framebuffer with configured background color, draws a logo if it does not overlap the message, and centers a short panic message. The kmsg screen walks `kmsg_dump_get_buffer()` data from the bottom upward and wraps long lines. QR mode compresses or directly encodes kmsg data using preallocated buffers, lays out a QR canvas with margin and scaling, and falls back to the user screen on failure.

## Dependencies

The file depends on Linux panic/kmsg dump infrastructure, fonts, highmem local mapping, printk buffers, logos, module parameters, zlib, UTS names, and init/module hooks. DRM dependencies include plane helpers, scanout buffer definitions, framebuffer/format metadata, rectangle helpers, drawing conversion helpers, panic locks, and internal CRTC/draw headers.

Conditional behavior depends on `CONFIG_LOGO`, `CONFIG_DRM_PANIC_SCREEN_QR_CODE`, `CONFIG_DRM_PANIC_SCREEN_QR_CODE_URL`, `CONFIG_DRM_PANIC_DEBUG`, and `CONFIG_DRM_KUNIT_TEST`.

## Integration Points

DRM core registration calls this file during device registration and unregister. Driver integration is intentionally small: a primary or display plane must provide `get_scanout_buffer()` returning a linear, writable scanout buffer in a format supported by `drm_draw_can_convert_from_xrgb8888()`. Drivers may provide `panic_flush()` to push the written buffer to hardware.

The QR path integrates with `drm_panic_qr.rs`, which creates the QR bitmap in a caller-provided buffer. KUnit tests are included through `tests/drm_panic_test.c` when enabled.

## Risks

The callback runs in panic context, so it cannot sleep, allocate, or rely on normal locking. The implementation preallocates QR buffers and uses try-lock and panic-safe mapping helpers, but driver callbacks must follow the same constraints. If a panic happens during modeset or buffer teardown, `get_scanout_buffer()` can fail and no screen is drawn.

Format support is deliberately narrow: one-plane formats convertible from XRGB8888 and 2/3/4 byte pixels. Unsupported layouts, missing maps/pages, or too-small screens produce no panic rendering or fallback behavior. The page-backed 24-bit cross-page path assumes a valid next page when a pixel straddles a boundary.

QR rendering is best effort. Compression or QR sizing can fail if logs exceed capacity, buffers were not allocated, screen size cannot support scale >= 2, or zlib returns an error. The debugfs trigger is explicitly marked unsafe and only approximates panic behavior.

## Test/Build Signals

Build signals include successful compilation across QR-enabled, QR-disabled, logo, debugfs, and KUnit configurations. Rust QR linkage must satisfy `drm_panic_qr_generate()` and `drm_panic_qr_max_data_size()` when QR is enabled.

Runtime signals include `drm_panic_is_enabled()` detecting eligible planes, registration logs reporting registered planes, debugfs test drawing when enabled, panic screens appearing in supported formats, QR mode falling back to the user screen on QR failure, and clean dumper unregistration during DRM device teardown.
