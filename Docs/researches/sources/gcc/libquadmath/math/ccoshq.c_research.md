# Research: sources/gcc/libquadmath/math/ccoshq.c

## Purpose
Implements complex quad-precision hyperbolic cosine `ccoshq`, including overflow-avoiding scaling for large real parts and explicit NaN/Inf handling.

## Important APIs/Data Structures
- Public API: `__complex128 ccoshq(__complex128 x)`.
- Classification/helpers: `fpclassifyq`, `fabsq`, `signbitq`, `copysignq`, `nanq`.
- Dependencies: `sincosq`, `expq`, `coshq`, `sinhq`, `math_check_force_underflow_complex`.
- Constants: `FLT128_MAX_EXP`, `FLT128_MIN`, `M_LN2q`, `HUGE_VALQ`.

## Control Flow
For finite real and imaginary parts, the function computes `sin(Im)`/`cos(Im)` and either evaluates the standard `cosh(a)cos(b) + i sinh(a)sin(b)` form or uses staged `expq(t)` scaling when `|Re|` is too large for direct hyperbolic evaluation. Separate branches handle infinite real parts, zero imaginary parts, and NaN-containing cases, choosing signed infinities or NaNs according to the C99 complex rules.

## Dependencies
Depends on the quad trigonometric and exponential stack plus the underflow-status helper infrastructure.

## Integration Points
This is used directly by `ccosq`, which computes complex cosine by rotating the input into `ccoshq`. Its overflow-avoidance logic mirrors `csinhq` and `cexpq`.

## Risks
Large-magnitude scaling paths are easy to break because they intentionally trade exact formulas for overflow-safe factorization. Special-value branches must also preserve signed zeros in the imaginary part where required.

## Test/Build Signals
No local tests are present. Build requires `sincosq`, `expq`, `coshq`, and `sinhq`; runtime signals are underflow normalization for tiny results and special-value propagation for infinite/NaN inputs.
