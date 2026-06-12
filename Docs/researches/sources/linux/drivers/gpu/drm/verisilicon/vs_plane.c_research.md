# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_plane.c

## Purpose
Provides shared Verisilicon plane helpers for DRM-format-to-hardware-format conversion and framebuffer DMA address calculation.

## Important APIs/Data Structures
`drm_format_to_vs_format()` fills `struct vs_format` with hardware color format, swizzle, and UV swizzle flag. `vs_fb_get_dma_addr()` computes the DMA start address for plane 0 of a framebuffer adjusted by source rectangle x/y offsets.

## Control Flow
Format conversion switches on DRM fourcc values for RGB 4444, 1555, 565, 8888, and 1010102 families, then separately chooses channel swizzle. Address calculation obtains the GEM DMA object, starts with `dma_addr + offsets[0]`, and adds min pitch for x plus pitch-scaled y.

## Dependencies
Uses DRM fourcc, framebuffer DMA helpers, GEM DMA helpers, Linux errno/printk, and `vs_plane.h`.

## Integration Points
`vs_primary_plane.c` uses both helpers during atomic updates to program format, swizzle, address, and stride registers.

## Risks
Unexpected formats only warn and leave prior `vs_format` fields potentially undefined, relying on plane format advertisement to prevent invalid inputs. Only plane 0 is handled, so multi-planar formats need future extension.

## Test/Build Signals
Build requires DRM GEM DMA helpers. Runtime tests should exercise every advertised RGB format and source rectangle offset handling.
