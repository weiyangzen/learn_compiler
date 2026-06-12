# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_param_dvs.h

## Purpose
`sh_css_param_dvs.h` defines DVS 6-axis geometry constants and declares DVS table lifecycle helpers.

## Important APIs/Data Structures
The header defines envelope minima, DVS block dimensions, block-count/table-dimension macros for luma and chroma, coordinate fractional bits, input byte width, XMEM alignment, byte sizing for binary-specific DVS 6-axis data, and the supported GDC interpolation method. It declares table generation, copy, and free functions for `struct ia_css_dvs_6axis_config`.

## Control Flow
There is no runtime flow. Compile-time macros calculate DVS table widths, heights, and bytes from frame or binary dimensions, with luma and chroma handled separately.

## Dependencies
The file includes `<linux/math.h>`, `<math_support.h>`, `<ia_css_types.h>`, and `"gdc_global.h"`. It depends on `round_up`, `DIV_ROUND_UP`, `HIVE_ISP_DDR_WORD_BYTES`, and GDC interpolation constants.

## Integration Points
The macros and declarations are consumed by DVS parameter generation and by the larger ISP parameter serialization path in `sh_css_params.c`. The byte-size macro is used when allocating DDR storage for DVS 6-axis parameters.

## Risks
The sizing macros assume YUV 4:2:0 style chroma dimensions and fixed 64-pixel block widths. `DVS_6AXIS_BYTES(binary)` assumes output 0 is the default supported resolution, as stated in the comment.

## Test/Build Signals
Build signals are successful compilation of DVS parameter code and GDC constants. Runtime signals should validate table sizes for video and capture binaries, especially even rounding of luma X blocks and chroma dimensions.
