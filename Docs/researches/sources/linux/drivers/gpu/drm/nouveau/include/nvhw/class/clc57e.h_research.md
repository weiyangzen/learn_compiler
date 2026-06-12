# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/class/clc57e.h

## Purpose
`clc57e.h` defines the NVC57E display window/surface class ABI. It describes surface size, storage, formats, per-plane memory, source/destination rectangles, present control, format-conversion coefficients, and input LUT state.

## Important APIs/data structures
`NVC57E_SET_SIZE`, `SET_STORAGE`, and `SET_PARAMS` describe the visible surface, block height, memory layout, pixel format, clamp-before-blend, UV swap, and format rounding. Supported formats include indexed/RGB, ARGB/XRGB/ABGR/XBGR, 10-bit formats, 16-bit/channel formats, and YUV 8/10/12-bit packed or planar forms.

Plane-related methods are `SET_PLANAR_STORAGE(b)`, `SET_CONTEXT_DMA_ISO(b)`, `SET_OFFSET(b)`, and `SET_POINT_IN(b)`. Scaling/rectangle methods include `SET_SIZE_IN` and `SET_SIZE_OUT`. `SET_PRESENT_CONTROL` selects minimum present interval, non-tearing versus immediate begin mode, and timestamp mode. `SET_FMT_COEFFICIENT_C00` through `C23` define a 3x4 conversion matrix, and ILUT methods configure interpolation, mirror, mode, size, DMA context, and offset.

## Control flow
There is no C control flow. The intended sequence is to describe storage and format, bind plane memory, define source and output sizes, set conversion coefficients and ILUT state when required, configure present behavior, and submit the update through the surrounding channel logic.

## Dependencies
The header has no includes and uses `_clC57e_h_`. It depends on display window method submission, DMA context handles for planes and ILUT, color-format conventions, and presentation/update control outside this file.

## Integration points
This file integrates with plane/window programming for NVC57E hardware. It is the translation layer for framebuffer layout, planar surfaces, source cropping, scaling destination size, color-format conversion, input LUT use, and present synchronization.

## Risks
Format definitions are similar but not identical to NVC37E: this file omits several N422R and three-plane variants present in the older header and adds format rounding controls. Reusing NVC37E assumptions can program unsupported formats or miss rounding behavior. Plane pitch/offset and size bit widths must match the selected format and scaling path. Incorrect coefficient or ILUT programming can visibly alter color.

## Test/build signals
Build signal is include/preprocessor success. Runtime coverage should exercise supported RGB and YUV formats, pitch and block-linear storage, per-plane offsets, source and output sizing, present modes, format rounding, conversion coefficients, and ILUT modes.
