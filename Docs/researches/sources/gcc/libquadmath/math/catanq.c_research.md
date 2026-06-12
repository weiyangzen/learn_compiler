# Research: sources/gcc/libquadmath/math/catanq.c

## Purpose
Implements complex quad-precision arc-tangent `catanq`, using asymptotic formulas for huge arguments and a mixed `atan2q`/logarithmic formulation otherwise.

## Important APIs/Data Structures
- Public API: `__complex128 catanq(__complex128 x)`.
- Classification/helpers: `fpclassifyq`, `fabsq`, `copysignq`, `nanq`, `hypotq`.
- Dependencies: `atan2q`, `logq`, `log1pq`, `__quadmath_x2y2m1q`, `math_check_force_underflow_complex`.
- Constants: `FLT128_EPSILON`, `M_PI_2q`, `M_LN2q`.

## Control Flow
Special NaN/Inf/zero values are handled first with explicit principal-value outputs. For very large components the function approximates the real part by `±pi/2` and computes a small imaginary correction. Otherwise it computes a carefully stabilized denominator for the real-part `0.5*atan2q(2*Re, den)` and then computes the imaginary part through logarithmic ratios, with a dedicated near-pole branch when `|Im| == 1` and `|Re|` is tiny. Underflow on tiny complex results is normalized at the end.

## Dependencies
Uses `quadmath-imp.h`, real quad logs/angles, `hypotq`, and the stable helper `__quadmath_x2y2m1q`.

## Integration Points
This is the trigonometric counterpart to `catanhq`; the two files share much of their numerical structure with real and imaginary parts swapped. Correct `atan2q` semantics feed directly into complex principal-value correctness here.

## Risks
The risk surface is dominated by branch-cut and cancellation control around `Im(x)=±1`, large-magnitude asymptotics, and the exact sign behavior for zero and infinite components.

## Test/Build Signals
No inline tests. Build requires the internal helper and dependent math stack; runtime signals are underflow normalization plus explicit NaN handling for invalid specials.
