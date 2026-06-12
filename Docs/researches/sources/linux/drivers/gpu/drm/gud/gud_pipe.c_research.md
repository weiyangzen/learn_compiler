# Research: sources/linux/drivers/gpu/drm/gud/gud_pipe.c

## Purpose

This file implements the GUD display pipeline operations: framebuffer damage handling, pixel format conversion, optional LZ4 compression, USB bulk transfer, asynchronous flushing, plane atomic validation, CRTC enable/disable, and plane atomic update.

## Important APIs/Data Structures

- Module parameter `gud_async_flush` enables queued asynchronous flushes through `system_long_wq`.
- Conversion helpers `gud_xrgb8888_to_r124()` and `gud_xrgb8888_to_color()` handle internal low-depth transfer formats.
- `gud_prep_flush()` prepares a `struct gud_set_buffer_req`, converts/copies framebuffer data into the bulk buffer or compression buffer, and optionally LZ4-compresses it.
- `struct gud_usb_bulk_context` wraps a USB SG request and timeout timer for bulk transfer.
- External functions implemented here are `gud_clear_damage()`, `gud_flush_work()`, `gud_plane_atomic_check()`, `gud_crtc_atomic_enable()`, `gud_crtc_atomic_disable()`, and `gud_plane_atomic_update()`.

## Control Flow

- Atomic plane check validates plane state, marks mode changes on rotation/format changes, requires exactly one active connector, builds a `gud_state_req` with mode, format, connector index, connector properties, and plane properties, then sends `GUD_REQ_SET_STATE_CHECK` to the device.
- CRTC enable sends controller enable, state commit, and display enable requests. Disable sends display disable and controller disable requests.
- Plane update clears queued asynchronous damage on disable or mode change, begins CPU access to the framebuffer, iterates DRM damage clips, and sends each clip to `gud_fb_handle_damage()`.
- Damage handling expands to full-frame updates when required by the device, queues into a shadow buffer when async flushing is enabled, or flushes synchronously.
- Flush preparation chooses the device transfer format, converts from XRGB8888 when needed, handles big-endian swabbing, copies data when compression cannot read directly from the framebuffer, builds the set-buffer request, and falls back to uncompressed transfer if LZ4 compression fails.
- `gud_flush_rect()` sends `GUD_REQ_SET_BUFFER` unless full-update semantics let it skip the request, then transfers bytes over USB bulk SG with a three-second timeout.

## Dependencies

This file depends on Linux USB SG, timers, LZ4, vmalloc, workqueue, and DRM atomic, damage, framebuffer, GEM, format-helper, rect, and GUD protocol APIs. It consumes `struct gud_device`, USB helpers, format mappings, and connector property serialization from `gud_internal.h`.

## Integration Points

- `gud_drv.c` wires these functions into DRM CRTC and plane helper tables and allocates the bulk/compression buffers they use.
- `gud_connector.c` supplies connector property serialization during state checks.
- USB gadget firmware receives state-check, state-commit, enable, set-buffer, and bulk framebuffer payloads generated here.
- DRM damage clips from userspace or fbdev updates determine how much framebuffer data is transferred.

## Risks

- The file notes likely big-endian breakage. Format conversion and byte-swapping paths need careful testing on non-little-endian systems.
- `gud_flush_damage()` can divide by `lines` after limiting by bulk length; if pitch exceeds `bulk_len`, `lines` can become zero and must be protected by earlier size assumptions.
- Async flushing copies damage into a shadow buffer and merges rectangles; races are controlled by `damage_lock`, but framebuffer lifetime and old queued framebuffer references are delicate.
- Compression statistics divide by `stats_actual_length`; debugfs consumers depend on transfers having occurred before ratio reporting.
- Imported buffers may be uncached for reads, so synchronous conversion paths can be slow and affect commit latency.

## Test/Build Signals

- Build signal: compile verifies current DRM damage/helper APIs and GUD protocol structs.
- Runtime signal: modeset state checks succeed, CRTC enable commits state, damaged rectangles appear on the USB display, async flush works when enabled, and debugfs stats show expected compression ratios.
- Failure signal: "Failed to flush framebuffer", USB SG timeout, rising `stats_num_errors`, or rejected `SET_STATE_CHECK` requests identify pipeline or gadget protocol problems.
