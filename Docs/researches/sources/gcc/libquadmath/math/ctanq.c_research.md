# Research: sources/gcc/libquadmath/math/ctanq.c

## Purpose
Implements complex quad-precision tangent `ctanq`, using a stable mixed trigonometric/hyperbolic formula and asymptotic handling for large imaginary parts.

## Important APIs/Data Structures
- Public API: `__complex128 ctanq(__complex128 x)`.
- Helpers: `finiteq`, `isinfq`, `fabsq`, `copysignq`, `nanq`, `sincosq`, `sinhq`, `coshq`, `expq`, `feraiseexcept`, `math_check_force_underflow_complex`.
- Constants: `FLT128_MAX_EXP`, `FLT128_MIN`, `M_LN2q`, `FE_INVALID`.

## Control Flow
Special non-finite cases are handled first, with infinite imaginary parts producing imaginary `±1` and tiny real corrections or zeros. For finite inputs the function uses `tan(x+iy) = (sin(2x)+i sinh(2y))/(cos(2x)+cosh(2y))`, implemented either through an asymptotic large-`|Im|` path where the imaginary part saturates to `±1` and the real part is scaled down by `exp(-2|Im|)`, or through direct sine/cosine and sinh/cosh terms with a stabilized denominator.

## Dependencies
Depends on `quadmath-imp.h`, `finiteq`, and the real trig/hyperbolic/exponential helpers.

## Integration Points
This is the trigonometric counterpart to `ctanhq` and shares its asymptotic structure. Correct behavior also relies on the same real `sincosq`, `sinhq`, and `coshq` infrastructure.

## Risks
Principal-value behavior for infinities and the large-imaginary asymptotic path are the biggest risk areas. Since the implementation suppresses dominant exponential factors deliberately, cutoff mistakes can flip the sign or scale of the residual real part.

## Test/Build Signals
No local tests. Build requires the supporting real functions; runtime signals include invalid exceptions for some infinite-real cases and underflow normalization for tiny finite outputs.
