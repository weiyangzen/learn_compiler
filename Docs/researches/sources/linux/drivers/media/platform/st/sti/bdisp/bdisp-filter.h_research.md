# Research: sources/linux/drivers/media/platform/st/sti/bdisp/bdisp-filter.h

## Purpose
`bdisp-filter.h` defines BDISP filter coefficient container types and fixed color-conversion matrices used by the STi BDISP driver.

## Important APIs/Data Structures
- `BDISP_HF_NB` is the number of horizontal filter coefficients, 64.
- `BDISP_VF_NB` is the number of vertical filter coefficients, 40.
- `struct bdisp_filter_h_spec` stores a 6.10 fixed-point min/max scale range and horizontal coefficient array.
- `struct bdisp_filter_v_spec` stores a 6.10 fixed-point min/max scale range and vertical coefficient array.
- `bdisp_rgb_to_yuv[]` is the RGB-to-YUV 601 conversion matrix.
- `bdisp_yuv_to_rgb[]` is the YUV-to-RGB conversion matrix.

## Control Flow
The header has no functions. Consumers include it to instantiate or compare filter and conversion data at compile time.

## Dependencies
It depends on fixed-width kernel integer types such as `u16`, `u8`, and `u32` being visible to the including file. It is included by `bdisp-debug.c`, and likely by BDISP hardware code that programs filters and color matrices.

## Integration Points
Filter specs describe the coefficient payloads consumed by BDISP scaling/filter programming. The color conversion arrays are used by debug code to identify whether a node’s input matrix matches RGB-to-YUV or YUV-to-RGB conversion, and by hardware code when programming color-space conversion.

## Risks
The static arrays are defined in a header, so every translation unit that includes it gets an internal-linkage copy. That is acceptable for `static const` data but should be considered if tables grow. Coefficient counts are hardware ABI values; mismatches with register programming loops can truncate or overrun filter data.

## Test/Build Signals
Build validation checks that all including files have the needed integer typedefs. Runtime validation is indirect: scaling quality and color-space conversion correctness depend on coefficient and matrix users programming BDISP registers consistently with these sizes and constants.
