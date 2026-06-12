# Research: sources/gcc/libquadmath/math/lgammaq_neg.c

## Purpose
Implements the specialized `lgamma` path for negative arguments in the range `-50 < x < -2`, where direct reflection is numerically fragile near poles and zeros.

## Important APIs/Data Structures
- `__float128 __quadmath_lgamma_negq(__float128 x, int *signgamp)`: exported helper used by `lgammaq.c`.
- Local trig helpers `lg_sinpi`, `lg_cospi`, and `lg_cotpi`.
- Precomputed zero locations `lgamma_zeros`, polynomial metadata arrays, and coefficients for adjusted local approximations.
- Uses `__quadmath_lgamma_productq` to build stable product corrections after shifting into a Stirling-safe range.

## Control Flow
- Finds the enclosing half-integer region from `floorq(-2 * x)`, detects exact poles, and determines the sign of `Gamma(x)`.
- For arguments near `[-3, -2]`, it expands around pretabulated zeros and evaluates an adjusted polynomial, then returns `log1pq(...)`.
- Otherwise it computes `log(sin(pi*x0)/sin(pi*x))` plus a gamma-ratio term between shifted positive arguments.
- The gamma-ratio path may first shift both arguments upward, accumulating a product adjustment with `__quadmath_lgamma_productq`, then applies a Stirling-style logarithmic comparison using `logq` and `log1pq`.

## Dependencies
- Includes `quadmath-imp.h`.
- Calls `floorq`, `fabsq`, `sinq`, `cosq`, `logq`, `log1pq`, and `__quadmath_lgamma_productq`.

## Integration Points
- Called only from `__quadmath_lgammaq_r` in `lgammaq.c`.
- Encapsulates the numerically hard negative subrange so the main file can keep a simpler high-level reflection path.

## Risks
- This code is dense with zero-centered expansions and sign logic; small mistakes can flip the sign or lose many bits near poles.
- It relies on precomputed zeros and polynomial metadata staying synchronized.

## Test/Build Signals
- Comments explicitly justify choosing `log` versus `log1p` in different subcases to avoid cancellation.
- Tests should target neighborhoods of poles and zeros, exact half-integer boundaries, and the transition back to the main `lgammaq.c` reflection path.
