# Research: sources/gcc/libquadmath/math/cacoshq.c

## Purpose
Implements complex quad-precision inverse hyperbolic cosine `cacoshq`, including branch-cut handling for zeros, infinities, and NaNs.

## Important APIs/Data Structures
- Public API: `__complex128 cacoshq(__complex128 x)`.
- Classification helpers: `fpclassifyq`, `signbitq`.
- Dependencies: `copysignq`, `nanq`, `__quadmath_kernel_casinhq`.
- Constants: `HUGE_VALQ`, `M_PIq`, `M_PI_2q`, `M_PI_4q`.

## Control Flow
The function classifies real and imaginary parts separately. It has dedicated branches for infinite imaginary parts, infinite real parts, NaNs, and signed zero. For ordinary finite nonzero inputs it rotates the argument by 90 degrees into `y = -Im(x) + i Re(x)`, calls `__quadmath_kernel_casinhq(y, 1)`, then post-processes signs to map the kernel result back onto the `cacosh` branch cut.

## Dependencies
Requires `quadmath-imp.h` and the shared complex inverse-hyperbolic kernel. It also depends on classification and sign helpers behaving consistently with C99 complex semantics.

## Integration Points
This function is one of several thin complex wrappers that reuse `__quadmath_kernel_casinhq` for the heavy numerical work. Its branch conventions need to stay aligned with `casinhq`, `cacosq`, and the general complex logarithm/square-root behavior.

## Risks
Special-value handling dominates the risk surface. Small changes to sign conventions or the `adj` interpretation of the shared kernel can silently break principal-value branch cuts.

## Test/Build Signals
No tests are local to the file. Build success requires the shared kernel symbol and math constants; runtime signals are mostly special-value propagation rather than explicit `feraiseexcept` calls here.
