# Research: sources/gcc/libquadmath/math/exp2q.c

## Purpose
Implements base-2 exponential `exp2q` for quad precision by splitting the exponent into integer and fractional parts.

## Important APIs/Data Structures
- Public API: `__float128 exp2q(__float128 x)`.
- Dependencies: `fabsq`, `scalbnq`, `expq`, `isinfq`, `math_check_force_underflow_nonneg`.
- Constants/macros: `FLT128_MAX_EXP`, `FLT128_MIN_EXP`, `FLT128_MANT_DIG`, `FLT128_EPSILON`, `M_LN2q`, `FLT128_MIN`, `FLT128_MAX`.

## Control Flow
If `x` is below the overflow threshold, the function next checks whether it is above the underflow threshold. In the normal range it splits `x` into integer `intx` and fractional `fractx`, approximating tiny fractions with `1+fractx` before scaling by `scalbnq`, otherwise computing `scalbnq(expq(M_LN2q*fractx), intx)`. Below the normal underflow threshold it returns zero-ish underflow values, and above the normal range it returns overflow/NaN through `FLT128_MAX * x`.

## Dependencies
Depends on `quadmath-imp.h`, `expq`, and the scaling helpers.

## Integration Points
This function is a thin composition layer over `expq` and integer scaling. It broadens the available quad transcendental API without maintaining a separate large approximation table.

## Risks
Casting the integer part to `int` relies on prior threshold checks staying correct. The small-fraction shortcut also depends on `FLT128_EPSILON` tuning so that `1+fractx` is a safe approximation.

## Test/Build Signals
No local tests. Build requires `expq` and `scalbnq`; runtime signals include underflow normalization for tiny positive outputs and overflow/NaN propagation through the final fallback.
