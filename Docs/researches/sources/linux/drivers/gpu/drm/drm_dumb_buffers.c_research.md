# Research: sources/linux/drivers/gpu/drm/drm_dumb_buffers.c

## Purpose

This file implements the shared DRM dumb-buffer ioctl helpers. Dumb buffers provide a simple, driver-independent userspace API for allocating scanout-capable backing storage, obtaining an mmap offset for it, and destroying the handle. The file also provides `drm_mode_size_dumb()` so drivers can safely calculate pitch and allocation size for common dumb-buffer creation paths.

## Important APIs/Data Structures

The main exported helper is `drm_mode_size_dumb()`. Ioctl-facing entry points are `drm_mode_create_dumb_ioctl()`, `drm_mode_mmap_dumb_ioctl()`, and `drm_mode_destroy_dumb_ioctl()`, each wrapping lower-level helpers. Internal or non-exported helpers include `drm_mode_align_dumb()`, `drm_mode_create_dumb()`, `drm_mode_mmap_dumb()`, and `drm_mode_destroy_dumb()`.

Important data structures are `struct drm_device`, `struct drm_driver`, `struct drm_file`, `struct drm_mode_create_dumb`, `struct drm_mode_map_dumb`, `struct drm_mode_destroy_dumb`, and `struct drm_format_info`. Driver callbacks used through `struct drm_driver` are `dumb_create` and optional `dumb_map_offset`; destruction uses GEM handle deletion for drivers that expose GEM handles.

## Control Flow

`drm_mode_create_dumb_ioctl()` receives ioctl data as `struct drm_mode_create_dumb`, calls `drm_mode_create_dumb()`, and clears `handle`, `pitch`, and `size` if creation fails. `drm_mode_create_dumb()` rejects devices without `driver->dumb_create`, rejects zero width, height, or bpp, performs 32-bit overflow checks for bytes-per-pixel, stride, and size, validates that `PAGE_ALIGN(size)` does not wrap to zero, clears output fields, and then delegates allocation to `dev->driver->dumb_create(file_priv, dev, args)`.

`drm_mode_size_dumb()` calculates a pitch from the requested color mode. It first asks `drm_driver_color_mode_format(dev, args->bpp)` for a matching DRM fourcc and, if found, uses `drm_format_info()` plus `drm_format_info_min_pitch()`. If no format is known but `bpp` is present, it supports legacy and compatibility values, warning once for unknown values while still estimating pitch from `width * DIV_ROUND_UP(bpp, 8)`. It rejects zero or oversized pitch, stores the 32-bit pitch in `args`, and calls `drm_mode_align_dumb()`.

`drm_mode_align_dumb()` rounds pitch to a hardware alignment when provided, defaults size alignment to `PAGE_SIZE`, rejects hardware size alignments that are not page-aligned, multiplies height by pitch with overflow checking, aligns the result, rejects zero size, and writes final `pitch` and `size`.

`drm_mode_mmap_dumb_ioctl()` calls `drm_mode_mmap_dumb()` and clears `offset` on error. The mmap helper requires `dumb_create` support, then either calls the driver's `dumb_map_offset` callback or falls back to `drm_gem_dumb_map_offset()`. `drm_mode_destroy_dumb_ioctl()` extracts the handle and calls `drm_mode_destroy_dumb()`, which rejects unsupported devices and deletes the GEM handle with `drm_gem_handle_delete()`.

## Dependencies

The file depends on DRM device, driver, dumb-buffer, fourcc/format, GEM, mode, and print headers, plus internal DRM CRTC/core headers. It uses kernel arithmetic helpers such as `DIV_ROUND_UP`, `roundup`, `ALIGN`, `IS_ALIGNED`, `PAGE_SIZE`, `PAGE_ALIGN`, `check_mul_overflow`, and `U32_MAX`.

Driver-side dependencies are the `dumb_create` callback for allocation and, optionally, `dumb_map_offset` for mmap offset generation. The default mmap path depends on GEM through `drm_gem_dumb_map_offset()`, and destroy depends on GEM handles through `drm_gem_handle_delete()`.

## Integration Points

These helpers are reached from DRM ioctl dispatch for dumb-buffer create, map-offset, and destroy operations. Display drivers integrate by setting `drm_driver.dumb_create` and usually relying on the default GEM map-offset and GEM handle deletion behavior. Drivers with hardware pitch or size alignment constraints can call `drm_mode_size_dumb()` from their `dumb_create` implementation before allocating the backing object.

The sizing helper integrates color-mode requests with the DRM format database through `drm_driver_color_mode_format()` and `drm_format_info_min_pitch()`. Its legacy fallback preserves compatibility with older userspace that sends arbitrary bpp values rather than a clean color mode known to the driver.

## Risks

Overflow and wraparound handling is central. Both `drm_mode_create_dumb()` and `drm_mode_size_dumb()` protect against oversized stride/size values, but driver callbacks must still honor the validated output semantics and not trust stale user-provided `handle`, `pitch`, or `size` fields. The create path clears output fields before invoking the driver because some userspace does not zero them; drivers depending on input values in those fields would be buggy.

The legacy bpp fallback intentionally guesses allocation size for unknown color modes and may over-allocate memory for compatibility. Hardware size alignment must be page-aligned or the helper rejects it, so drivers with unusual non-page-aligned hardware requirements would need additional handling. The destroy helper assumes GEM handle semantics; drivers that do not use GEM handles must provide the driver-specific behavior expected by the wider DRM dumb-buffer contract.

## Test/Build Signals

Build signals include successful compilation of this file into the DRM core and resolution of `drm_mode_size_dumb()` for drivers that call it. Runtime signals include successful `DRM_IOCTL_MODE_CREATE_DUMB` returning nonzero `handle`, valid `pitch`, and page-aligned nonzero `size`; failed create calls clearing those fields; successful `DRM_IOCTL_MODE_MAP_DUMB` returning a nonzero mmap offset or clearing it on error; and destroy calls removing the GEM handle so later use of the handle fails.

Useful edge cases are zero width/height/bpp, extreme bpp or dimensions that overflow 32-bit stride or size, unknown bpp values that should warn once but still size through the fallback, page-aligned and non-page-aligned hardware size alignments, and devices lacking `dumb_create`, which should return `-ENOSYS`.
