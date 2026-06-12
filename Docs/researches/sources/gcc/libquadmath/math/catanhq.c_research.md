# Research: sources/gcc/libquadmath/math/catanhq.c

## Purpose
Implements complex quad-precision inverse hyperbolic tangent `catanhq` with separate asymptotic, near-singularity, and generic formulas.

## Important APIs/Data Structures
- Public API: `__complex128 catanhq(__complex128 x)`.
- Classification/helpers: `fpclassifyq`, `fabsq`, `copysignq`, `nanq`, `hypotq`.
- Dependencies: `logq`, `log1pq`, `atan2q`, `__quadmath_x2y2m1q`, `math_check_force_underflow_complex`.
- Constants: `FLT128_EPSILON`, `M_PI_2q`, `M_LN2q`.

## Control Flow
The function first resolves all NaN/Inf/zero cases explicitly. For very large real or imaginary parts it uses asymptotic formulas giving imaginary part near `±pi/2` and a small real correction. For ordinary magnitudes it computes the real part from logarithmic ratios, with a dedicated near-pole path when `|Re| == 1` and `|Im|` is tiny, then computes the imaginary part as `0.5*atan2q(2*Im, den)` where `den` is chosen carefully to avoid cancellation using `__quadmath_x2y2m1q` in sensitive regions. A final underflow helper normalizes exception behavior on tiny complex outputs.

## Dependencies
Depends on `quadmath-imp.h`, `atan2q`, quad logs, `hypotq`, and the internal helper for stable `x^2 + y^2 - 1` evaluation.

## Integration Points
This is a complex inverse-trigonometric/hyperbolic endpoint that shares structural ideas with `catanq`. Its use of `atan2q` and stable denominator construction ties it closely to the real angle infrastructure.

## Risks
The file has multiple numerically sensitive thresholds and separate formulas around the singular set `Re(x)=±1`. Branch-cut and cancellation bugs here are easy to introduce because correctness depends on both logarithmic and angular parts agreeing.

## Test/Build Signals
No dedicated tests are present. Build success requires the internal helper `__quadmath_x2y2m1q` and the quad log/angle stack; runtime signals include underflow normalization and NaN propagation in invalid special cases.
