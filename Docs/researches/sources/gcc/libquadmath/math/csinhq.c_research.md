# Research: sources/gcc/libquadmath/math/csinhq.c

## Purpose
Implements complex quad-precision hyperbolic sine `csinhq`, including overflow-safe scaling and explicit special-value behavior.

## Important APIs/Data Structures
- Public API: `__complex128 csinhq(__complex128 x)`.
- Classification/helpers: `fpclassifyq`, `fabsq`, `signbitq`, `copysignq`, `nanq`, `feraiseexcept`.
- Dependencies: `sincosq`, `expq`, `sinhq`, `coshq`, `math_check_force_underflow_complex`.
- Constants: `FLT128_MAX_EXP`, `FLT128_MIN`, `M_LN2q`, `HUGE_VALQ`, `FE_INVALID`.

## Control Flow
The function normalizes the real-part sign, then for finite inputs computes `sin(Im)`/`cos(Im)` and either uses the direct `sinh(a)cos(b) + i cosh(a)sin(b)` form or a staged `expq` scaling path when the real part is too large. Separate branches cover infinite real parts, NaN/infinite imaginary parts, and exact zeros, with sign restoration performed through `negate` and signed-zero logic.

## Dependencies
Requires `quadmath-imp.h`, the real hyperbolic/exponential stack, and fenv support.

## Integration Points
This is the hyperbolic counterpart to `csinq`, and `ctanhq` depends conceptually on similar hyperbolic building blocks. Its large-real-part strategy mirrors `ccoshq`.

## Risks
Special-case behavior is intricate because the function tracks the sign of the original real part separately from the magnitude used in the finite path. Overflow-safe scaling is another maintenance hotspot.

## Test/Build Signals
No local tests. Build depends on `sincosq`, `expq`, `sinhq`, and `coshq`; runtime signals include `FE_INVALID` for invalid NaN/Inf combinations and underflow normalization on tiny finite outputs.
