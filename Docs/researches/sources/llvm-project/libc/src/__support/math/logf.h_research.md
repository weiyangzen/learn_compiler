# Research: sources/llvm-project/libc/src/__support/math/logf.h

## Purpose
Implements `math::logf(float)` as a correctly rounded single-precision natural logarithm based on the RLIBM single-polynomial approach.

## Important APIs/data structures
The public API is `LIBC_INLINE float logf(float x)`. It uses `FPBits<float>`, `common_constants_internal` lookup tables `R`, `RD`, and `LOG_R`, hard-coded exceptional bit patterns, `LOG_2`, and a degree-5 polynomial evaluated in double precision.

## Control flow
The function classifies by raw float bits. It handles selected hard-to-round cases, normalizes subnormals, returns `-inf` for zero with divide-by-zero signaling, returns quiet NaN for negative finite inputs, propagates infinities/NaNs as required, and preserves exact powers of two on non-FMA targets. Normal inputs are decomposed into exponent and mantissa, reduced via a 7-bit table index, evaluated with a polynomial in `v = r*u - 1`, then combined with exponent and `log(f)` table terms before casting to float.

## Dependencies
It includes `common_constants.h`, FPUtil fenv/FPBits/PolyEval/except-value/multiply-add utilities, common/config macros, optimization macros, and CPU feature macros.

## Integration points
This is the core float natural logarithm support function. `log1pf` reuses a related log evaluator for its larger-input path, and the constants align with other single-precision logarithm implementations.

## Risks
Correct rounding depends on the exception table and on FMA-conditional exact reduction. Subnormal normalization, zero/negative error reporting, and signaling NaN quieting are high-risk behavior points.

## Test/build signals
Exhaustive float testing is appropriate. Include all rounding modes, FMA and non-FMA targets, subnormals, exact powers of two, values around one, hard-to-round bit patterns, infinities, quiet/signaling NaNs, and errno/fenv checks.
