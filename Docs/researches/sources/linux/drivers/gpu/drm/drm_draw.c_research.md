# Research: sources/linux/drivers/gpu/drm/drm_draw.c

## Purpose
`drm_draw.c` provides small DRM drawing primitives for simple CPU-side rendering into an `iosys_map`. It converts XRGB8888 colors into a limited set of DRM framebuffer formats, blits 1-bit source bitmaps as foreground pixels, and fills 16-, 24-, and 32-bit destination buffers.

## Important APIs/Data Structures
- `drm_draw_can_convert_from_xrgb8888(format)` advertises supported destination formats.
- `drm_draw_color_from_xrgb8888(color, format)` converts a single XRGB8888 pixel through helpers from `drm_format_internal.h`.
- `drm_draw_blit16()`, `drm_draw_blit24()`, and `drm_draw_blit32()` copy foreground pixels from a 1-bpp source bitmap into destination memory.
- `drm_draw_fill16()`, `drm_draw_fill24()`, and `drm_draw_fill32()` fill rectangular regions with a packed color.
- The file writes through `struct iosys_map`, allowing callers to target regular system memory or I/O memory without open-coded pointer access.

## Control Flow
Format checks and color conversion are switch statements over DRM fourcc formats. Blit and fill functions use nested `y`/`x` loops and calculate byte offsets from `dpitch`, pixel width, and bytes per pixel. Blit functions call `drm_draw_is_pixel_fg()` from `drm_draw_internal.h`; only foreground source pixels update the destination.

## Dependencies
The code depends on Linux `iosys-map` write helpers, DRM fourcc constants, internal pixel conversion helpers, and the inline bitmap helper declared in `drm_draw_internal.h`. It exports all public functions with `EXPORT_SYMBOL`.

## Integration Points
These primitives are intended for other DRM code that needs minimal text or panic-style drawing without a full rendering pipeline. Callers must provide destination pitch, source pitch, dimensions, scale, and a preconverted foreground/fill color of the correct width.

## Risks
Unsupported formats return false or convert to zero after a `WARN_ONCE`. The loops do not bounds-check destination maps or validate pitches, so callers must ensure dimensions fit the mapped buffer. The 24-bit functions write bytes in little-endian BGR order from the packed `u32`, which is easy to misuse if callers assume native 32-bit stores.

## Test/Build Signals
Build coverage requires `drm_format_internal.h`, `iosys_map_wr()`, and exported symbols to resolve. Behavioral tests should cover all supported formats, foreground-only blits, non-unit scale, 24-bit byte ordering, and invalid format warnings.
