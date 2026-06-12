# Research: sources/gcc/libquadmath/math/casinhq_kernel.c

## Purpose
Provides the shared finite-nonzero complex inverse-hyperbolic-sine kernel `__quadmath_kernel_casinhq`, with an `adj` mode used to support multiple public complex inverse functions.

## Important APIs/Data Structures
- Internal API: `__complex128 __quadmath_kernel_casinhq(__complex128 x, int adj)`.
- Core helpers: `fabsq`, `copysignq`, `hypotq`, `sqrtq`, `logq`, `log1pq`, `clogq`, `csqrtq`, `atan2q`.
- Threshold constants: `FLT128_EPSILON`, `FLT128_MIN`, `FLT128_MANT_DIG`.

## Control Flow
The kernel reduces the problem to the first quadrant using absolute values, then selects among several magnitude/shape regions: very large arguments use `clogq` of a rotated/scaled surrogate; near-real inputs with tiny imaginary parts use `hypotq` and direct `atan2q`; near-imaginary inputs around and above `|Im| = 1` use specialized formulas that avoid cancellation; small-magnitude cases use `log1pq`-based expansions; and the fully general case computes `csqrtq(1+x^2)` and then `clogq(x + sqrt(1+x^2))`. At the end it restores the original quadrant signs, with `adj` changing whether the imaginary sign follows `x` or the transformed branch convention.

## Dependencies
This file is deeply dependent on the rest of the quadmath stack: complex log/sqrt, real sqrt/log/hypot, and the exception helpers from `quadmath-imp.h`.

## Integration Points
It is the numerical core behind `casinhq`, `cacoshq`, and `cacosq`. The `adj` parameter is the mechanism that lets those wrappers share one stable implementation while changing the returned imaginary branch.

## Risks
This is one of the most branch-dense files in the set. Risks include subtle branch-cut errors, cancellation around `|Im| ≈ 1`, underflow/overflow in intermediate formulas, and accidental divergence between wrapper expectations and the kernel’s `adj` semantics.

## Test/Build Signals
No unit tests are present in the file. Build success requires a large slice of libquadmath to compile together; runtime validation is mostly via correct finite-region behavior and exception/underflow handling in downstream helper calls.
