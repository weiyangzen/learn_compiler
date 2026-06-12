# Research: sources/llvm-project/libc/src/__support/mathvec/expf.h

## Purpose
implements templated SIMD `expf` for `cpp::simd<float, N>` by evaluating in double lanes and narrowing to float.

## Important APIs/Data Structures
`mathvec::inline_exp<N>(cpp::simd<double, N>)` computes vector double exp approximations, and `mathvec::expf<N>(cpp::simd<float, N>)` handles float input classification and narrowing.

- Includes: `"expf_utils.h"`, `"src/__support/CPP/simd.h"`, `"src/__support/FPUtil/FPBits.h"`, `"src/__support/common.h"`.
- Visible symbols detected in this file: `inline_exp`, `shift`, `inv_ln2`, `ln2_hi`, `ln2_lo`, `c0`, `c1`, `c2`, `c3`, `expf`.

## Control Flow
`expf` masks overflow/underflow special ranges, converts lanes to double, calls `inline_exp`, optionally patches a non-FMA hard-to-round input, and selects special results per lane. `inline_exp` rounds `x/log(2)`, reduces by high/low log2 parts, evaluates a degree-5 expm1 polynomial, and scales through `exp_lookup`.

## Dependencies
It depends on `expf_utils.h`, libc `cpp::simd`, `FPBits<float>`, common macros, and optionally `LIBC_TARGET_CPU_HAS_FMA_DOUBLE` for the hard-to-round patch.

## Integration Points
This is vector math support for callers that operate on libc SIMD abstractions; it composes with `common_constants.h` through `expf_utils.h`.

## Risks
Risks include lane-wise special selection, overflow/underflow thresholds, non-FMA rounding correction, and assuming double intermediate precision is available and efficient for the target vector width.

## Test/Build Signals
Signals include SIMD width builds, vector exp accuracy comparisons against scalar expf, overflow/underflow mask tests, and FMA/non-FMA target builds.
