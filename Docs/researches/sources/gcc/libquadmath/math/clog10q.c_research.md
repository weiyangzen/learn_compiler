# Research: sources/gcc/libquadmath/math/clog10q.c

## Purpose
Implements complex base-10 logarithm `clog10q` with scaling and `log1p`-based paths to stabilize magnitudes near 1 and avoid overflow/underflow.

## Important APIs/Data Structures
- Public API: `__complex128 clog10q(__complex128 x)`.
- Helpers: `fpclassifyq`, `fabsq`, `signbitq`, `copysignq`, `scalbnq`, `hypotq`, `log1pq`, `log10q`, `atan2q`, `__quadmath_x2y2m1q`.
- Constants: `LOG10_2`, `PI_LOG10E`, `M_LOG10Eq`, `FLT128_MAX`, `FLT128_MIN`, `FLT128_EPSILON`, `FLT128_MANT_DIG`.

## Control Flow
Zero input is handled specially by returning a negative infinite real part and a signed branch-angle imaginary part. For non-NaN finite components, the function orders magnitudes, rescales them when huge or subnormal, then selects among several `log1pq` fast paths when `|z|` is near 1; otherwise it falls back to `log10q(hypotq(...)) - scale*LOG10_2`. The imaginary part is always `M_LOG10Eq * atan2q(Im, Re)`. NaN and infinity mixtures are handled by returning `HUGE_VALQ` or NaN in the real part and NaN in the imaginary part.

## Dependencies
Requires `quadmath-imp.h`, stable `atan2q`, `hypotq`, and the internal `__quadmath_x2y2m1q` helper for `x^2+y^2-1` near cancellation.

## Integration Points
This is the base-10 companion to `clogq` and shares almost identical structure with a different scale factor. Any callers implementing scientific/engineering formatting or analysis on quad complex values depend on its branch behavior.

## Risks
Near-unit-magnitude optimization paths are easy to break because they depend on careful thresholding and `log1p` identities. Branch-angle handling at signed zeros also matters for standards conformance.

## Test/Build Signals
No local tests are present. Build depends on `log10q`, `atan2q`, and `__quadmath_x2y2m1q`; runtime observables include the intentional divide-by-zero behavior at the origin and stable results near `|z| = 1`.
