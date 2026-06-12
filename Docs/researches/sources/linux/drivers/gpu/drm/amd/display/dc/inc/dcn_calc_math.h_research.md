# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/dcn_calc_math.h

## Purpose
`dcn_calc_math.h` declares floating-point math helpers used by DCN bandwidth calculations. It wraps common min/max, rounding, modulus, power, logarithm, and absolute-value operations behind DCN-specific names.

## Important APIs/data structures
The header declares `dcn_bw_mod`, `dcn_bw_min2`, `dcn_bw_max`, `dcn_bw_max2`, `dcn_bw_floor2`, `dcn_bw_floor`, `dcn_bw_ceil2`, `dcn_bw_ceil`, `dcn_bw_max3`, `dcn_bw_max5`, `dcn_bw_pow`, `dcn_bw_log`, and `dcn_bw_fabs`.

There are no structs or enums in this header; it is purely a function declaration surface.

## Control flow
DCN calculation code calls these helpers while evaluating display mode support, bandwidth, prefetch, watermark, and clock equations. The helpers abstract the actual math implementation and make the calculation code closer to spreadsheet-derived formulas.

## Dependencies
The header itself has no includes beyond its guard. Implementations must provide C math behavior compatible with kernel build constraints, especially where floating point is conditionally compiled.

## Integration points
The functions integrate with `dcn_calcs.h` and DCN bandwidth validation code. They sit below the calculation data structures and above platform-specific validation.

## Risks
Floating-point use in kernel display code is build-configuration sensitive. Rounding behavior must remain consistent with the spreadsheet or DML assumptions, because small differences can alter validation thresholds or watermark values.

## Test/build signals
Build signals include successful linkage of all math helpers in DCN bandwidth builds, including configurations that gate floating-point code. Test signals should compare helper outputs for edge values and validate known DCN mode calculations against expected results.
