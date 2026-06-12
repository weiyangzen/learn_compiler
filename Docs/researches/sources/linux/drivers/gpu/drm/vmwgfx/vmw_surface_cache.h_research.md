# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmw_surface_cache.h

## Purpose
`vmw_surface_cache.h` provides inline helpers for SVGA3D surface layout calculations: format descriptor lookup, mip dimensions, block sizing, serialized byte sizes, pixel/image offsets, screen-target format tests, and dirty-tracking location conversion.

## Important APIs/Data Structures
- `vmw_surface_get_desc()` returns an `SVGA3dSurfaceDesc` for a format with invalid-format fallback.
- `vmw_surface_get_mip_size()`, `vmw_surface_get_size_in_blocks()`, `vmw_surface_calculate_pitch()`, and `vmw_surface_get_image_buffer_size()` compute per-image layout.
- `vmw_surface_get_serialized_size()` and `_extended()` compute whole mip/layer/sample storage needs.
- `struct vmw_surface_mip`, `struct vmw_surface_cache`, and `struct vmw_surface_loc` cache mip-chain layout and byte-offset decoded locations.
- `vmw_surface_setup_cache()`, `vmw_surface_get_loc()`, `vmw_surface_inc_loc()`, and min/max location helpers support dirty-tracking box generation.

## Control Flow
Callers first set up a cache from base dimensions, format, mip count, layer count, and sample count. Setup walks each mip, calculates row/image/total bytes, and rejects zero-sized derived dimensions. Later code maps backing-store offsets to sheet, layer/mip subresource, and x/y/z coordinates, then adjusts inclusive touched-byte locations into exclusive box endpoints.

## Dependencies
The header depends on `device_include/svga3d_surfacedefs.h` for descriptors and block metadata, `drm/vmwgfx_drm.h` for `struct drm_vmw_size`, and kernel math macros such as `ARRAY_SIZE`, `max_t`, `min_t`, and `__KERNEL_DIV_ROUND_UP`.

## Integration Points
Surface creation, validation, dirty tracking, CPU blits, and screen-target checks can use these helpers to keep host/guest surface layout calculations consistent with SVGA3D definitions. The dirty-tracking cache is designed to feed SVGA3dBox-style update ranges.

## Risks
Some functions clamp multiplications to `U32_MAX`, while others accumulate with plain `u32` or `size_t`; callers must still validate extreme mip/layer counts. Planar surfaces use a different byte calculation path that ignores pitch. `vmw_surface_setup_cache()` multiplies row stride by sample count but `mip->bytes` is calculated without samples, so readers must preserve the intended sheet/sample semantics.

## Test/Build Signals
Build coverage should include formats with block compression, planar YUV, invalid formats, multisample surfaces, and maximum mip counts. Runtime tests should compare serialized sizes and offsets against known SVGA3D descriptor expectations and verify dirty boxes at subresource boundaries.
