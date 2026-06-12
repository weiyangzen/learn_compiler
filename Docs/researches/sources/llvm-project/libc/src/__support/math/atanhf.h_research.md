# Research: sources/llvm-project/libc/src/__support/math/atanhf.h

## Purpose
Implements `math::atanhf(float x)` with polynomial handling for small inputs and log-based evaluation otherwise.

## Important APIs/Data Structures
Exports `LIBC_INLINE float atanhf(float x)`. Uses `FPBits<float>`, `acoshf_internal::log_eval`, local odd polynomial coefficients, and fenv invalid/divide-by-zero signaling.

## Control Flow
The function classifies |x| >= 1 first: NaNs return NaN, |x|=1 raises divide-by-zero and returns signed infinity, and |x|>1 raises invalid and returns quiet NaN. Small values return identity or an odd polynomial. Remaining values use `0.5 * log_eval((1+x)/(1-x))`.

## Dependencies
Depends on `acoshf_utils.h`, `FEnvImpl`, `FPBits`, config macros, and optimization macros.

## Integration Points
This is the float hyperbolic arctangent backend and reuses log support from acosh utilities rather than defining a local log table.

## Risks
Domain boundary behavior at |x|=1 is sensitive because errno/fenv must match libm expectations. Cancellation near x=0 and near x=1 needs testing.

## Test/Build Signals
Signals include domain/fenv tests for |x| >= 1, NaN signaling, tiny inputs, polynomial interval checks, and comparison to high-precision atanh.
