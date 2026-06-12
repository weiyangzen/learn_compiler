# Research: sources/gcc/libquadmath/math/coshq.c

## Purpose
Implements quad-precision hyperbolic cosine `coshq`, with region-specific formulas that trade between cancellation control and overflow avoidance.

## Important APIs/Data Structures
- Public API: `__float128 coshq(__float128 x)`.
- Representation helper: `ieee854_float128`.
- Dependencies: `expm1q`, `expq`.
- Constants: `one`, `half`, `huge`, `ovf_thresh`.

## Control Flow
The function takes the absolute value by clearing the sign bit, returns `x*x` for NaN/Inf, returns exactly `1` for tiny magnitudes, uses `1 + expm1q(x)^2/(2*expq(x))` for small values near zero, uses `(exp(x) + 1/exp(x))/2` up to a moderate threshold, uses `0.5*expq(x)` up to near-overflow, then splits `expq(x/2)` into `0.5*w*w` near the overflow ceiling before finally returning `huge*huge` for definite overflow.

## Dependencies
Depends on `quadmath-imp.h`, `expq`, and `expm1q`.

## Integration Points
This function is used directly by complex functions such as `ccoshq`, `csinhq`, and `ctanhq`. Its overflow-safe regimes matter for any code that builds complex transcendental identities from real hyperbolic primitives.

## Risks
The threshold constants and formula switches are numerically sensitive. A wrong cutoff can either lose accuracy near zero or overflow prematurely in large-argument paths.

## Test/Build Signals
No local tests exist. Build success requires `expq` and `expm1q`; runtime signals are mostly natural overflow/NaN propagation and the exact `cosh(0)=1` fast path.
