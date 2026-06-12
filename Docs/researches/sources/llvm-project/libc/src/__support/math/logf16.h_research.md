# Research: sources/llvm-project/libc/src/__support/math/logf16.h

## Purpose
Implements half-precision `math::logf16(float16)` when float16 support is enabled.

## Important APIs/data structures
The public API is `LIBC_INLINE float16 logf16(float16 x)`. `logf16_internal` defines an FMA-dependent `ExceptValues<float16, N_LOGF16_EXCEPTS>` table. The algorithm uses `FPBits<float16>`, lookup tables from `expxf16_internal` such as `LOGF_F` and `ONE_OVER_F_F`, and a degree-3 float polynomial for `log(1 + d/f)`.

## Control flow
Special cases handle NaNs, zero, one, infinity, and negative input with appropriate quieting and fenv/errno behavior. The optional exception table catches hard-to-round values. Subnormal inputs are normalized, the mantissa is split into a table index and residual, the residual is reduced with `multiply_add`, and the polynomial result is added to the table log and exponent-scaled `LOGF_2` before casting to float16.

## Dependencies
It uses float16 feature macros, `expxf16_utils.h`, errno/fenv macros, FPUtil fenv/FPBits/PolyEval/cast/except-value/multiply-add utilities, config/optimization macros, and CPU feature macros.

## Integration points
This header is the float16 natural-log counterpart to `log2f16` and shares the half-precision exponential/log constants. FMA and accurate-pass macros change its exception table and rounding behavior.

## Risks
Half precision permits exhaustive testing, and the duplicate non-FMA exception entry in the table should be watched if the table is regenerated. The main functional risks are subnormal normalization, hard-to-round table completeness, and domain/pole signaling.

## Test/build signals
Build with `LIBC_TYPES_HAS_FLOAT16`, FMA and non-FMA configurations. Runtime tests should cover all half encodings or targeted exhaustive categories, hard-to-round table entries, NaNs, infinities, zeros, negative values, one, and all rounding modes.
