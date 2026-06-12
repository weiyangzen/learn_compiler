# Research: sources/gcc/libquadmath/math/csqrtq.c

## Purpose
Implements complex quad-precision square root `csqrtq`, using scaled formulas to avoid overflow/underflow and preserve the principal branch.

## Important APIs/Data Structures
- Public API: `__complex128 csqrtq(__complex128 x)`.
- Helpers: `fpclassifyq`, `fabsq`, `copysignq`, `nanq`, `scalbnq`, `hypotq`, `sqrtq`, `math_check_force_underflow`.
- Constants: `FLT128_MAX`, `FLT128_MIN`, `FLT128_MANT_DIG`, `HUGE_VALQ`.

## Control Flow
Special NaN/Inf combinations are handled first. For ordinary finite values, the function treats pure-real and pure-imaginary inputs as simpler subcases, and otherwise rescales very large or very small components before computing `d = hypot(Re, Im)`. It then chooses formulas based on the sign of the real part so that either `r = sqrt((d+Re)/2)` or `s = sqrt((d-Re)/2)` is computed without catastrophic cancellation, deriving the companion component through the identity `2*Re(res)*Im(res)=Im(x)` and finally rescaling back if needed.

## Dependencies
Requires `quadmath-imp.h` and stable real `hypotq`, `sqrtq`, and scaling helpers.

## Integration Points
`csqrtq` is a core complex primitive and is also used by `__quadmath_kernel_casinhq` in its general-case branch.

## Risks
This file is numerically sensitive because the chosen formulas are specifically designed to avoid cancellation and intermediate overflow. Any change to scaling thresholds or the sign/branch restoration logic can break principal-value behavior.

## Test/Build Signals
No local tests. Build success depends on the real sqrt/hypot/scaling stack; runtime signals include underflow forcing on tiny result components and correct NaN/Inf propagation.
