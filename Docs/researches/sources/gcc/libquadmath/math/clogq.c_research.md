# Research: sources/gcc/libquadmath/math/clogq.c

## Purpose
Implements complex natural logarithm `clogq`, with magnitude rescaling and specialized near-1 formulas to reduce cancellation.

## Important APIs/Data Structures
- Public API: `__complex128 clogq(__complex128 x)`.
- Helpers: `fpclassifyq`, `fabsq`, `signbitq`, `copysignq`, `scalbnq`, `hypotq`, `log1pq`, `logq`, `atan2q`, `__quadmath_x2y2m1q`.
- Constants: `M_PIq`, `M_LN2q`, `FLT128_MAX`, `FLT128_MIN`, `FLT128_EPSILON`, `FLT128_MANT_DIG`.

## Control Flow
At the origin, the function returns a negative infinite real part and a signed branch-angle imaginary part. For finite non-NaN inputs it swaps absolute values to work with `absx >= absy`, rescales huge or tiny magnitudes, then chooses between several `log1pq`-based paths when the modulus is near 1 and a general `logq(hypotq(...)) - scale*ln2` path otherwise. The imaginary part is always `atan2q(Im, Re)`. Inputs containing infinities or NaNs bypass these paths and return `HUGE_VALQ` or NaN as appropriate.

## Dependencies
Depends on `quadmath-imp.h`, `atan2q`, `hypotq`, `logq`, `log1pq`, and `__quadmath_x2y2m1q`.

## Integration Points
`clogq` is a core complex primitive reused directly by `cpowq`, `cexpq` clients, and the shared complex inverse-hyperbolic kernel. Its branch-cut conventions influence many higher-level complex functions.

## Risks
The near-unit optimizations and scaling logic are numerically delicate. Any sign or branch-angle mistake at zero, negative reals, or huge/subnormal magnitudes will cascade into `cpowq` and inverse complex functions.

## Test/Build Signals
No inline tests exist. Build success requires the real logarithm/angle infrastructure and the internal cancellation helper; runtime divide-by-zero at the origin is intentional and part of the API contract.
