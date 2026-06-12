# Research: sources/gcc/libquadmath/math/ctanhq.c

## Purpose
Implements complex quad-precision hyperbolic tangent `ctanhq`, with separate formulas for finite values and asymptotic handling for infinite real parts.

## Important APIs/Data Structures
- Public API: `__complex128 ctanhq(__complex128 x)`.
- Helpers: `finiteq`, `isinfq`, `fabsq`, `copysignq`, `nanq`, `sincosq`, `sinhq`, `coshq`, `expq`, `feraiseexcept`, `math_check_force_underflow_complex`.
- Constants: `FLT128_MAX_EXP`, `FLT128_MIN`, `M_LN2q`, `FE_INVALID`.

## Control Flow
The file first treats non-finite inputs: infinite real parts map to real `±1` with a signed-zero imaginary part, pure zero-imaginary inputs return unchanged, and invalid combinations return NaNs, sometimes raising `FE_INVALID`. For finite inputs it uses the identity `(sinh(2x)+i sin(2y))/(cosh(2x)+cos(2y))`, implemented either via an asymptotic large-`|Re|` path where the real part saturates to `±1` and the imaginary part is scaled by `exp(-2|Re|)`, or via direct `sinh/cosh/sin/cos` building blocks with a carefully stabilized denominator.

## Dependencies
Depends on `quadmath-imp.h`, real hyperbolic/trigonometric/exponential helpers, and `finiteq`.

## Integration Points
This is the hyperbolic counterpart to `ctanq`. Both rely on the same style of asymptotic scaling and denominator stabilization.

## Risks
Large-real asymptotics and special-value conventions are the main maintenance risks. The code intentionally avoids overflow by dropping negligible terms, so threshold errors can corrupt the tiny imaginary correction.

## Test/Build Signals
No embedded tests. Build requires `finiteq`, `expq`, `sincosq`, `sinhq`, and `coshq`; runtime signals include explicit invalid exceptions for some infinite-imaginary inputs and underflow normalization on tiny results.
