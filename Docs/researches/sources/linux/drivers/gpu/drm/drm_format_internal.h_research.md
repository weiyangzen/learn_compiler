# Research: sources/linux/drivers/gpu/drm/drm_format_internal.h

## Purpose
This private header defines inline per-pixel conversion primitives used by `drm_format_helper.c`. It converts raw 32-bit input pixels, mostly XRGB8888 and one ARGB8888 case, into packed raw pixels for lower-depth, channel-swizzled, alpha-filled, grayscale, and 10-bit RGB destination formats.

## Important APIs/Data Structures
- XRGB8888 conversion helpers include `drm_pixel_xrgb8888_to_r8_bt601()`, RGB332, RGB565, RGB565BE, RGBX/RGBA5551, XRGB/ARGB1555, RGB888, BGR888, ARGB8888, XBGR8888, BGRX8888, ABGR8888, XRGB/ARGB2101010, and XBGR/ABGR2101010.
- `drm_pixel_argb8888_to_argb4444()` converts ARGB8888 to ARGB4444.
- All helpers take and return `u32`; callers decide how many low-order bits are meaningful and how to pack them into destination memory.

## Control Flow
Each helper masks and shifts channels out of the input pixel into the destination bit layout. Alpha-producing conversions set opaque alpha bits where the source X channel should become alpha. `drm_pixel_xrgb8888_to_r8_bt601()` computes luma with integer BT.601 weights. Big-endian RGB565 is implemented by converting to RGB565 then applying `swab16()`. 10-bit conversion expands 8-bit channels into 10-bit channels by shifting and replicating high bits into low bits.

## Dependencies
The header depends only on Linux bit helpers, integer types, and byte-swap helpers. It is included by `drm_format_helper.c` and is not a public DRM API.

## Integration Points
The line converters in `drm_format_helper.c` pass these functions as per-pixel callbacks and then pack returned values into 8-, 16-, 24-, or 32-bit destination scanlines. Hardware drivers generally consume the exported format helper wrappers rather than including this header directly.

## Risks
All conversions assume little-endian raw pixel interpretation except where a helper explicitly swaps bytes. The `u32` return type is sufficient for current outputs but would not cover formats wider than 32 bits. XRGB inputs have no real alpha channel, so alpha conversions always synthesize opaque alpha or preserve filler bits depending on layout. Any new helper must match the packing expectations in `drm_format_helper.c`.

## Test/Build Signals
Build signals are indirect through `drm_format_helper.c`. Unit-style coverage should compare known source pixels against expected channel masks, alpha-filled outputs, BT.601 luma values, RGB565 byte-swapped output, and 10-bit channel expansion.
