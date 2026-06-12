# Research: sources/gcc/libquadmath/math/csinq.c

## Purpose
Implements complex quad-precision sine `csinq`, using real-angle sine/cosine with hyperbolic factors or overflow-safe asymptotics for large imaginary parts.

## Important APIs/Data Structures
- Public API: `__complex128 csinq(__complex128 x)`.
- Classification/helpers: `fpclassifyq`, `fabsq`, `signbitq`, `copysignq`, `nanq`, `feraiseexcept`.
- Dependencies: `sincosq`, `coshq`, `sinhq`, `expq`, `math_check_force_underflow_complex`.
- Constants: `FLT128_MAX_EXP`, `FLT128_MIN`, `M_LN2q`, `HUGE_VALQ`, `FE_INVALID`.

## Control Flow
The function normalizes the real-part sign first. For finite inputs it computes `sin(Re)`/`cos(Re)` and either evaluates `cosh(Im)sin(Re) + i sinh(Im)cos(Re)` directly or, when `|Im|` is large, uses scaled exponentials to avoid overflow while preserving the dominant `±i` growth. It has dedicated branches for infinite imaginary parts, zero cases, and NaN/infinite real parts.

## Dependencies
Depends on `quadmath-imp.h`, real trig/hyperbolic/exponential primitives, and the underflow helper.

## Integration Points
This function is structurally parallel to `csinhq`; both are used to provide the full complex transcendental surface for quad precision.

## Risks
Branch correctness hinges on preserving signs through the normalization step and handling infinite imaginary inputs without accidental finite-path overflow.

## Test/Build Signals
No inline tests. Build requires `sincosq`, `sinhq`, `coshq`, and `expq`; runtime signals include invalid exceptions for certain NaN/Inf combinations and underflow normalization for tiny outputs.
