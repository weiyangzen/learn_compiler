# Research: sources/gcc/libquadmath/math/cacosq.c

## Purpose
Implements complex quad-precision arc-cosine `cacosq`, combining direct transformation through `casinq` for special/simple cases with a shared inverse-hyperbolic kernel for the general case.

## Important APIs/Data Structures
- Public API: `__complex128 cacosq(__complex128 x)`.
- Classification helpers: `fpclassifyq`.
- Dependencies: `casinq`, `__quadmath_kernel_casinhq`.
- Constants: `M_PI_2q`.

## Control Flow
If either component is infinite/NaN or the value is exactly zero, the function computes `y = casinq(x)` and converts via `acos(z) = pi/2 - asin(z)`, negating the imaginary part. Otherwise it rotates the input to `y = -Im(x) + i Re(x)`, calls `__quadmath_kernel_casinhq(y, 1)`, and swaps components to obtain the principal complex acos result.

## Dependencies
Uses `quadmath-imp.h`, the complex asin entry point, and the shared `casinh` kernel.

## Integration Points
This function sits in the same transformation family as `casinq`, `cacoshq`, and `casinhq`. Correct interoperation with `casinq` is important because special-case values intentionally use that path instead of duplicating logic.

## Risks
Branch-cut correctness depends on the distinction between the special `casinq` route and the kernel route. The `pi/2 - asin` conversion can also expose signed-zero subtleties in the real component.

## Test/Build Signals
No embedded tests. Build requires `casinq` and `__quadmath_kernel_casinhq`; runtime behavior is mostly determined by special-value propagation and consistency with C99 complex principal values.
