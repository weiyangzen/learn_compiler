# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/calcs/dcn_calc_math.c

## Purpose
This file implements small floating-point math helpers used by DCN bandwidth calculation code. The comments identify it as hardware-provided formula support code, not conventional kernel-style math.

## Important APIs/data structures
- NaN-aware helpers: `dcn_bw_mod()`, `dcn_bw_min2()`, `dcn_bw_max2()` return the non-NaN argument when one input is NaN.
- Integer/float extrema: `dcn_bw_max()`, `dcn_bw_max3()`, and `dcn_bw_max5()`.
- Rounding helpers: `dcn_bw_floor2()`, `dcn_bw_floor()`, `dcn_bw_ceil()`, and `dcn_bw_ceil2()`.
- Power/absolute/log helpers: `dcn_bw_pow()`, `dcn_bw_fabs()`, and `dcn_bw_log()`.

## Control flow
Most helpers are direct arithmetic wrappers. `dcn_bw_pow()` recursively computes integer powers by exponent halving and handles negative integer exponents by reciprocal. `dcn_bw_log()` manipulates the float exponent bits to approximate log base 2, then recursively converts to arbitrary base when needed.

## Dependencies
The file includes `os_types.h` and `dcn_calc_math.h`. It depends on `ASSERT()` for nonzero significance checks and uses a local `isNaN(number)` macro based on self-inequality.

## Integration points
These helpers are called throughout generated DML calculation code such as `dcn_calc_auto.c` to preserve expected formula behavior, rounding, and NaN handling.

## Risks
`dcn_bw_log()` type-puns a float through `int *`, which is sensitive to compiler aliasing and representation assumptions. `dcn_bw_pow()` assumes effectively integer exponents despite taking `float`. Rounding helpers use simple casts and constants rather than libc semantics. Changing these helpers can alter DML mode validation results.

## Test/build signals
The DML Makefile applies floating-point CFLAGS and suppresses tautological-compare warnings for this object. Runtime/model signals include stable bandwidth-calculation outputs and no unexpected NaN, divide-by-zero, or recursion behavior in DML test cases.
