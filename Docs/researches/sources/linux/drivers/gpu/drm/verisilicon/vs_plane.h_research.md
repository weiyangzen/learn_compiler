# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_plane.h

## Purpose
Declares shared Verisilicon plane helpers, hardware plane format enums, swizzle enums, and coordinate packing macros.

## Important APIs/Data Structures
`VSDC_MAKE_PLANE_SIZE()` and `VSDC_MAKE_PLANE_POS()` pack 15-bit width/height or x/y values. `enum vs_color_format` and `enum vs_swizzle` encode hardware format fields. `struct vs_format` groups color, swizzle, and UV swizzle. The header declares `drm_format_to_vs_format()`, `vs_fb_get_dma_addr()`, and `vs_primary_plane_init()`.

## Control Flow
No executable flow. It defines the contract between generic plane helpers and the primary plane implementation.

## Dependencies
Includes Linux types and DRM device, framebuffer, plane, and rect headers.

## Integration Points
Used by `vs_plane.c`, `vs_primary_plane.c`, and `vs_crtc.c`. The enum values feed `VSDC_FB_CONFIG_FMT()` and swizzle register fields.

## Risks
Packed positions mask to 15 bits; callers must validate sizes before programming. Several YUV enum values exist before YUV format handling is implemented.

## Test/Build Signals
Compile validates enum/macro references. Runtime signals are correct coordinate packing and format register programming for advertised primary-plane formats.
