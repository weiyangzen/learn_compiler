# Research: sources/gcc/libquadmath/math/log10q.c

## Purpose
Implements base-10 logarithm for quad precision using argument reduction plus rational approximations shared with the natural-log family.

## Important APIs/Data Structures
- `__float128 log10q(__float128 x)`: exported logarithm.
- Static helpers `neval` and `deval`.
- Coefficient tables `P/Q` for `log(1+x)` style regions and `R/S` for the `z = 2(x-1)/(x+1)` region.
- Split constants `L10EA`, `L10EB`, `L102A`, `L102B`, and threshold `SQRTH`.

## Control Flow
- Rejects zero, negative, and non-finite inputs with standard libm-style special returns.
- Uses `frexpq` to split the input into mantissa and exponent.
- For large exponent offsets it transforms to the `z = 2(x-1)/(x+1)` form and evaluates a rational function in `z^2`.
- Near 1 it instead uses a `log(1+x)` style polynomial and subtracts `0.5*z`.
- The final result combines the fractional logarithm with `e * log10(2)` using split constants to limit cancellation.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `frexpq` and `fabsq`.

## Integration Points
- Shares its approximation structure with `log2q` and `log1pq`; only the final base-conversion constants differ materially.
- Depends on `frexpq` to handle denormals correctly.

## Risks
- The split constants are essential for precision; collapsing them would degrade hard cases.
- Domain behavior is encoded through arithmetic identities like `(-1 / fabsq(x))`, so simplification could alter exception behavior.

## Test/Build Signals
- Comments document theoretical peak relative-error targets for both approximation regimes.
- Tests should cover values near 1, exact powers of 10, subnormals, negatives, zero, infinities, and NaNs.
