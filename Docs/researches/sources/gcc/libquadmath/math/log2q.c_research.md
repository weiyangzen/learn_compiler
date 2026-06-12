# Research: sources/gcc/libquadmath/math/log2q.c

## Purpose
Implements base-2 logarithm for quad precision by combining `frexpq` reduction with rational approximations.

## Important APIs/Data Structures
- `__float128 log2q(__float128 x)`: exported base-2 log.
- Static helpers `neval` and `deval`.
- Coefficient tables `P/Q` and `R/S`.
- Constants `SQRTH` and `LOG2EA`.

## Control Flow
- Handles zero, negative, infinity, NaN, and exact `x == 1` first.
- Uses `frexpq` to reduce the argument to a mantissa/exponent pair.
- For exponent offsets outside `[-2, 2]`, applies the `z = 2(x-1)/(x+1)` transform and a rational correction in `z^2`.
- Otherwise switches to a `log(1+x)`-style polynomial around 1.
- Converts the fractional natural-log-style estimate to base 2 and adds the extracted exponent.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `frexpq` and `fabsq`.

## Integration Points
- Parallel implementation to `log10q`, sharing the same approximation machinery but different final scaling.
- Depends on `frexpq` for denormal-safe mantissa extraction.

## Risks
- The final combination `z += y; z += x; z += e;` is compact but fragile; algebraic rearrangement can change rounding.
- Special-case returns intentionally use arithmetic expressions that set standard exceptions.

## Test/Build Signals
- Comments record theoretical peak relative errors for both approximation regions.
- Tests should include powers of two, subnormals, arguments near one, negatives, zero, and non-finite values.
