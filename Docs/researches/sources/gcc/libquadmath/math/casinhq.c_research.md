# Research: sources/gcc/libquadmath/math/casinhq.c

## Purpose
Implements complex quad-precision inverse hyperbolic sine `casinhq`, handling special values explicitly and delegating ordinary finite work to a shared kernel.

## Important APIs/Data Structures
- Public API: `__complex128 casinhq(__complex128 x)`.
- Classification helpers: `fpclassifyq`, `copysignq`, `nanq`.
- Dependency kernel: `__quadmath_kernel_casinhq(x, 0)`.

## Control Flow
The function first classifies real and imaginary parts. It has explicit branches for infinite imaginary parts, infinite/NaN real parts, and exact zero. Only for finite nonzero values does it call `__quadmath_kernel_casinhq` with `adj = 0`, leaving all region-specific numerics to the kernel.

## Dependencies
Depends on `quadmath-imp.h` for classifications, constants, and quad complex support, plus the shared kernel implementation.

## Integration Points
This is the primary entry point that the kernel is named after. It also serves as a building block for `casinq` and is logically related to `cacoshq` and `cacosq`, which reuse the same kernel with different rotations and `adj` settings.

## Risks
The main risk lies in preserving principal-value rules for infinities/NaNs before the kernel is reached. Because ordinary inputs are delegated, any kernel regression will surface here immediately.

## Test/Build Signals
No local tests. Build requires the kernel symbol to link; runtime signals are mainly special-value outputs and any exception behavior triggered by downstream kernel/log/sqrt calls.
