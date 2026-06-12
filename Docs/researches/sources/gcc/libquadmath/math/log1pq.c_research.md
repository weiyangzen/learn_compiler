# Research: sources/gcc/libquadmath/math/log1pq.c

## Purpose
Computes `log(1 + x)` in quad precision with better accuracy than `logq(1 + x)` near zero.

## Important APIs/Data Structures
- `__float128 log1pq(__float128 xm1)`: exported function taking `x` in `log(1+x)`.
- Large coefficient sets `P* / Q*` and `R* / S*`.
- Split constants `C1`, `C2` for `ln(2)` and threshold `sqrth`.
- Uses `ieee854_float128` for direct classification.

## Control Flow
- Handles NaN/Inf, signed zero, and tiny inputs first; very small `xm1` triggers `math_check_force_underflow` and may return directly.
- Rewrites the problem as either `x = xm1` or `x = 1 + xm1` depending on magnitude.
- Rejects arguments where `1 + x <= 0`, returning `-inf` for exactly `-1` and NaN otherwise.
- Uses `frexpq` to split exponent and mantissa, then chooses between a `z = 2(x-1)/(x+1)` approximation for farther-from-1 values and a direct `x - x^2/2 + x^3 P/Q` expansion near 1.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `fabsq`, `frexpq`, and `math_check_force_underflow`.

## Integration Points
- Supports negative-`lgamma` code paths that need accurate `log1p` behavior near zero or near `-1`.
- Shares coefficient/evaluation style with `log2q` and `log10q`, but preserves the `1+x` contract directly.

## Risks
- The branch between using `xm1` directly and reconstructing `1 + xm1` is important for precision near zero.
- Domain behavior around `x = -1` and very small subnormals is easy to regress if simplified.

## Test/Build Signals
- The header includes accuracy claims and theoretical peak relative-error comments.
- Tests should emphasize tiny `x`, values near `-1`, arguments near the `sqrth` split, and comparison against `logq(1+x)` in cancellation-heavy cases.
