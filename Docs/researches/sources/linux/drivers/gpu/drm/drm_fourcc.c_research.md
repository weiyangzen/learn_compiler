# Research: sources/linux/drivers/gpu/drm/drm_fourcc.c

## Purpose
This file provides DRM pixel-format metadata and legacy format mapping. It maps bpp/depth or command-line color modes to DRM fourcc values, stores the central table of `struct drm_format_info`, allows drivers to override format info for modifiers, and computes block size, bpp, and minimum pitch.

## Important APIs/Data Structures
- `drm_mode_legacy_fb_format()` maps legacy bpp/depth pairs to fourcc formats.
- `drm_driver_legacy_fb_format()` applies driver mode-config quirks for host byte order and XBGR 30 bpp preference.
- `drm_driver_color_mode_format()` maps fbdev-style color modes to fourcc formats.
- `__drm_format_info()` searches the built-in static `struct drm_format_info` table.
- `drm_format_info()` is the public checked lookup.
- `drm_get_format_info()` lets `dev->mode_config.funcs->get_format_info` override metadata for a format/modifier pair.
- `drm_format_info_block_width()`, `drm_format_info_block_height()`, `drm_format_info_bpp()`, and `drm_format_info_min_pitch()` derive layout parameters.

## Control Flow
Legacy mapping uses switch statements over bpp and depth, returning invalid for unsupported combinations. Driver mapping then rewrites selected formats if mode-config quirks request host-endian formats or XBGR2101010. Format lookup linearly scans the static format table for an exact fourcc match. `drm_get_format_info()` consults a driver callback first and falls back to the built-in table.

The format table describes indexed, depth-only, RGB, alpha, floating/high-depth RGB, multi-plane alpha, YUV, packed/block, and subsampled formats. Helper functions guard invalid plane indices, default block width/height to 1 if the table leaves them zero, compute bpp from `char_per_block` and block dimensions, and compute minimum pitch with rounded-up integer arithmetic.

## Dependencies
The file depends on DRM fourcc definitions, DRM device mode-config quirks and callbacks, and basic Linux kernel helpers. It is consumed by framebuffer validation, fbdev format selection, DMA address calculations, and format conversion helpers.

## Integration Points
`drm_framebuffer.c` uses format info to validate framebuffer creation, pitches, block sizes, and modifiers. `drm_fb_helper.c` uses legacy and color-mode mapping for fbdev emulation format selection. Memory-manager helpers use format bpp and block dimensions for offsets and damage copies. Driver-specific `get_format_info` can specialize metadata for modifier-dependent layouts.

## Risks
The built-in lookup is a linear table and must stay consistent with UAPI fourcc definitions. Incorrect `char_per_block`, block dimensions, or subsampling metadata propagates into pitch validation, address calculation, and plane sizing. Formats with zero block size require non-linear modifiers and need special handling in framebuffer validation. Host-endian compatibility quirks affect legacy fbdev and ADD_FB behavior, especially on big-endian machines.

## Test/Build Signals
Build signals are core DRM compilation and any driver using format helpers. Test signals include expected bpp/depth-to-fourcc mapping, quirk rewriting, successful lookup of supported formats, warning on unsupported public lookups, correct plane bpp and block dimensions for planar and block formats, and minimum pitch calculations for odd widths.
