# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dml_inline_defs.h

## Purpose
This header provides small inline math helpers used throughout DML calculation code. It wraps lower-level `dcn_calc_math.h` helpers with DML-specific names and adds a few convenience functions for min/max combinations, rounding, log2 extraction, power, modulo, multiple rounding, and absolute value.

## Important APIs/Data Structures
- `dml_min()`, `dml_min3()`, `dml_min4()` and `dml_max()`, `dml_max3()`, `dml_max4()`, `dml_max5()` provide double-returning min/max helpers.
- `dml_ceil()`, `dml_floor()`, `dml_round()`, `dml_ceil_2()`, `dml_ceil_ex()`, and `dml_floor_ex()` wrap DML rounding behavior and return zero for zero granularity in most variants.
- `dml_log2(double x)` extracts the exponent bits from an IEEE-754 double and returns the base-2 exponent.
- `dml_pow()`, `dml_fmod()`, `dml_round_to_multiple()`, and `dml_abs()` support common DML arithmetic.
- There are no data structures in this file.

## Control Flow
All functions are `static inline`; control is simple expression-level dispatch:
1. Min/max helpers compose two-argument wrappers.
2. Rounding helpers guard zero granularity where applicable and call `dcn_bw_ceil2()`/`dcn_bw_floor2()`.
3. `dml_log2()` type-puns the double to inspect exponent bits directly.
4. `dml_round_to_multiple()` handles zero multiple, exact multiple, and up/down rounding based on the `up` flag.

## Dependencies
- Includes `dcn_calc_math.h` for `dcn_bw_min2`, `dcn_bw_max2`, `dcn_bw_ceil2`, `dcn_bw_floor2`, `dcn_bw_pow`, and `dcn_bw_mod`.
- Includes `dml_logger.h`, although the visible functions here do not directly log.
- Assumes IEEE-754 double representation for `dml_log2()`.

## Integration Points
- Used by `display_mode_vba.c`, `dml1_display_rq_dlg_calc.c`, and other DML calculation files for spreadsheet-compatible math.
- Rounding and log behavior directly affects hardware register encodings, watermarks, bandwidth calculations, and power-of-two geometry.

## Risks
- `dml_log2()` is a fast exponent extraction, not a general mathematical log2. It returns the floor exponent for normal positive powers/ranges and is unsafe for zero, negative, NaN, denormal, or non-IEEE representations.
- The type-punning in `dml_log2()` can be sensitive to strict-aliasing/compiler behavior.
- Returning zero on zero granularity may hide caller bugs.
- `dml_round_to_multiple()` operates on unsigned integers and can underflow or overflow if called with unexpected values near limits.

## Test/Build Signals
- Build coverage ensures the wrapper functions are type-correct for DML call sites.
- Unit-style checks should cover exact powers of two, non-power-of-two values, zero granularity behavior, up/down multiple rounding, and negative inputs to `dml_abs()`/`dml_round()`.
- Golden DML output comparisons are the most important signal because small rounding changes can alter register programming.
