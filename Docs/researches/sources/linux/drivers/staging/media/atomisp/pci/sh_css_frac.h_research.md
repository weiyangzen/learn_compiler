# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_frac.h

## Purpose
`sh_css_frac.h` provides inline fixed-point conversion helpers that fit signed and unsigned 16-bit precision values into the ISP vector element precision.

## Important APIs/Data Structures
The exported APIs are `sDIGIT_FITTING(int v, int a, int b)` and `uDIGIT_FITTING(unsigned int v, int a, int b)`. Supporting macros derive signed/unsigned ISP register bit widths, shifts, fraction-bit adjustments, and min/max clamp ranges from `ISP_VEC_ELEMBITS`.

## Control Flow
Each helper right-shifts the input from 16-bit precision to ISP precision, optionally applies an additional fraction-bit shift if the source precision exceeds the target, then clamps the result to the signed or unsigned ISP value range.

## Dependencies
The file includes `<linux/minmax.h>` for `clamp_t()` and `"mamoiada_params.h"` for `ISP_VEC_ELEMBITS`. It is used where host tables must be packed for ISP kernels, such as MACC coefficient conversion.

## Integration Points
Parameter serialization code calls these helpers before writing fixed-point tables to DDR for firmware. Their behavior is coupled to ISP coefficient shifts such as `SH_CSS_MACC_COEF_SHIFT`.

## Risks
The helpers only handle positive `fit_shift`; negative shifts are ignored rather than shifting left, so callers must pass compatible source/target fraction formats. Shifting signed negative values is implementation-sensitive in C, and the macros assume `ISP_VEC_ELEMBITS` values that keep shifts valid.

## Test/Build Signals
Compile-time inclusion verifies the macro dependencies. Useful tests would feed boundary values around signed/unsigned min/max, source fraction widths below/equal/above target widths, and coefficient conversion paths in `sh_css_params.c`.
