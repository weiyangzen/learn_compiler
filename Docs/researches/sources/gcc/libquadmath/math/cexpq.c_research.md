# Research: sources/gcc/libquadmath/math/cexpq.c

## Purpose
Implements complex quad-precision exponential `cexpq`, with scaling to avoid overflow in the real exponent and explicit handling of infinite or NaN components.

## Important APIs/Data Structures
- Public API: `__complex128 cexpq(__complex128 x)`.
- Classification/helpers: `fpclassifyq`, `fabsq`, `signbitq`, `copysignq`, `nanq`, `feraiseexcept`.
- Dependencies: `sincosq`, `expq`, `math_check_force_underflow_complex`.
- Constants: `FLT128_MAX_EXP`, `FLT128_MIN`, `M_LN2q`, `HUGE_VALQ`, `FE_INVALID`.

## Control Flow
For finite inputs, the function computes `sin(Im)`/`cos(Im)` and then either evaluates `exp(Re)` times those factors directly or peels off one or two large chunks `t` from the real part to keep intermediates in range before the final `expq`. Separate branches handle infinite real parts, zero imaginary parts, and invalid combinations with infinite/NaN imaginary parts, sometimes raising `FE_INVALID` explicitly.

## Dependencies
Depends on `quadmath-imp.h`, the real exponential implementation, trigonometric helpers, and floating-point environment support.

## Integration Points
This function is used by `cpowq` and any code requiring Euler-form complex exponentials. Its overflow-avoidance structure is mirrored by `ccoshq` and `csinhq`.

## Risks
The staged scaling logic is numerically subtle and tied to `FLT128_MAX_EXP`. Incorrect special-case handling would affect `cpowq` semantics, especially for NaN/Inf combinations where C99 requires specific propagation and exception behavior.

## Test/Build Signals
No file-local tests. Build requires `expq`, `sincosq`, and fenv support; runtime signals include `FE_INVALID` on invalid special cases and underflow normalization for tiny finite outputs.
