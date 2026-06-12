# Research: sources/linux/drivers/gpu/drm/drm_format_helper.c

## Purpose
This file implements generic framebuffer copy, byte-swap, and pixel-format conversion helpers for DRM drivers. It focuses on moving clipped framebuffer regions from CPU-visible source mappings into destination mappings, often for simple display hardware that cannot scan out XRGB8888 or needs manual conversion.

## Important APIs/Data Structures
- `drm_format_conv_state_init()`, `drm_format_conv_state_copy()`, `drm_format_conv_state_reserve()`, and `drm_format_conv_state_release()` manage reusable temporary conversion storage.
- `drm_fb_clip_offset()` computes the byte offset of a clip's top-left pixel for a framebuffer plane.
- `drm_fb_memcpy()` copies clipped framebuffer data without conversion and supports multi-plane formats.
- `drm_fb_swab()` byte-swaps 16- or 32-bit pixels.
- Exported conversion helpers include XRGB8888 to RGB332, RGB565, RGB565BE, XRGB1555, ARGB1555, RGBA5551, RGB888, BGR888, ARGB8888, ABGR8888, XBGR8888, BGRX8888, XRGB2101010, ARGB2101010, GRAY8, MONO, and GRAY2, plus ARGB8888 to ARGB4444.
- Key structures are `struct iosys_map`, `struct drm_framebuffer`, `struct drm_rect`, `struct drm_format_conv_state`, and `struct drm_format_info`.

## Control Flow
The common transform path computes clipped width and height, optionally reserves temporary storage for uncached source reads or I/O-memory destinations, advances the source pointer by clip offset, and processes scanlines through a format-specific line conversion function. I/O-memory destinations are handled by converting into a temporary CPU buffer and then using `memcpy_toio()`.

Line conversion helpers optimize 32-bit source conversions by packing 8-, 16-, 24-, or 32-bit destination pixels in little-endian chunks, then handling trailing pixels. Most exported conversion functions set a destination pixel size and call the common transform wrapper with the correct per-pixel converter from `drm_format_internal.h`.

Monochrome and 2-bit grayscale conversions are two-stage: they copy one XRGB8888 line into temporary storage, convert to 8-bit luma with BT.601 weighting, then pack luma into 1-bit or 2-bit destination bytes. Raw memcpy walks every format plane and computes per-plane bpp, byte count, source offset, and destination pitch.

## Dependencies
This file depends on Linux I/O mapping helpers, `iosys_map`, slab allocation, DRM rectangle helpers, framebuffer metadata, fourcc format information, and private pixel conversion helpers in `drm_format_internal.h`. It assumes most transform inputs are single-plane XRGB8888-like sources; comments explicitly note missing multi-plane support for transform paths.

## Integration Points
Simple display drivers and fbdev backends use these helpers in damage-update paths, shadow-buffer flushes, and primary-plane helpers when hardware native formats differ from userspace-compatible XRGB8888. The temporary state object is intended to live in driver plane state or update context and be reused across conversions.

## Risks
Most conversion paths do not support multi-plane source formats; using them outside their documented source format can produce warnings or incorrect output. Source mappings in I/O memory are a TODO for transform and memcpy paths. The temporary storage pointer returned by `reserve` becomes invalid after later reserve calls. `drm_fb_swab()` silently warns and returns for unsupported pixel sizes. MONO and GRAY2 packing begin at the first bit of the destination byte and leave alignment requirements to callers.

## Test/Build Signals
Build signals include `CONFIG_DRM` helpers and drivers that call the exported conversion APIs. Runtime tests should exercise clipped copies, non-zero pitches, I/O-memory destinations, uncached source hints, every exported conversion format, odd clip widths with trailing pixels, sub-byte MONO/GRAY2 packing, and temporary state release without leaks.
