# Research: sources/linux/include/drm/drm_fourcc.h

## Purpose
`drm_fourcc.h` describes DRM pixel format metadata and helper APIs around fourcc formats, format planes, chroma subsampling, block dimensions, bits per pixel, pitch, and legacy bpp/depth mapping.

## Important APIs/Data Structures
`DRM_FORMAT_MAX_PLANES` is four. Host-endian aliases select common RGB formats based on `__BIG_ENDIAN`. `struct drm_format_info` stores the fourcc, legacy depth, number of planes, bytes/characters per block, block width/height, horizontal/vertical chroma subsampling, alpha/YUV/color-indexed flags. Inline helpers classify packed/semiplanar/planar YUV and sampling modes, and compute per-plane width/height. Public APIs include `__drm_format_info()`, `drm_format_info()`, `drm_get_format_info()`, legacy format mapping, color-mode mapping, block width/height, bpp, and minimum pitch.

## Control Flow
Framebuffer and plane validation look up `drm_format_info` from a fourcc/modifier pair, derive plane dimensions and pitch requirements, and use metadata to validate buffers or program hardware. Drivers can override format info through mode config hooks referenced by `drm_get_format_info()`.

## Dependencies
It includes `linux/math.h`, `linux/types.h`, and UAPI `drm_fourcc.h`, and forward-declares `drm_device`.

## Integration Points
It is consumed by framebuffer objects, GEM framebuffer helpers, format conversion helpers, plane state validation, and driver-specific mode config format hooks.

## Risks
`cpp` is aliased with `char_per_block`; new code should prefer block-based fields. Formats intended only for nonlinear modifiers may have zero generic block information, requiring driver-specific format info. Subsampling calculations must handle odd dimensions correctly.

## Test/Build Signals
Tests should cover lookup of RGB/YUV formats, plane width/height for subsampled formats, min pitch, block dimensions, modifier-specific format info, legacy bpp/depth mapping, and big-endian host aliases.
