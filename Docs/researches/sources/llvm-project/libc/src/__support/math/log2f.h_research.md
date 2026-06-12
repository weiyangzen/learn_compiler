# Research: sources/llvm-project/libc/src/__support/math/log2f.h

## Purpose
Implements `math::log2f(float)` as a correctly rounded single-precision base-2 logarithm.

## Important APIs/data structures
The public API is `LIBC_INLINE float log2f(float x)`. It uses `FPBits<float>`, `common_constants_internal` lookup tables for reciprocal/reduced logarithm data, hard-to-round switch cases, and a double-precision polynomial for `log2(1 + v)` over the reduced interval.

## Control flow
The function classifies small/subnormal, exceptional, and large inputs by raw bits. Subnormals are normalized by multiplying by `2^23` and adjusting the exponent; zeros, negatives, infinities, and NaNs return the required special results. Normal inputs extract seven leading mantissa bits for a lookup index, compute the unbiased exponent contribution, reduce `u` to `v = r*u - 1`, evaluate a polynomial, and combine `m + LOG2_R[index] + polynomial` before casting to float.

## Dependencies
It depends on `common_constants.h`, FPUtil fenv/bit/polynomial/exception-value/multiply-add helpers, config and CPU feature macros, and `LIBC_UNLIKELY`.

## Integration points
This header provides the float `log2` entry point and shares the same table family as `logf`. It is sensitive to `LIBC_TARGET_CPU_HAS_FMA_FLOAT`, `LIBC_TARGET_CPU_HAS_FMA_DOUBLE`, and `LIBC_MATH_HAS_SKIP_ACCURATE_PASS`.

## Risks
Correct rounding relies on the hard-coded exceptional cases and on exact reduction differing between float-FMA and double paths. Subnormal normalization and the non-FMA special case for powers of two are common regression points.

## Test/build signals
Tests should include exhaustive float coverage where feasible, all rounding modes, subnormals, zeros, negative values, powers of two, values near one, infinities/NaNs, and FMA versus non-FMA builds.
