# Research: sources/llvm-project/libc/src/__support/math/erfcf16.h

## Purpose
Implements `math::erfcf16(float16 x)` with half-specific polynomial intervals and exceptional values.

## Important APIs/Data Structures
Exports `LIBC_INLINE float16 erfcf16(float16 x)`. It uses an `COEFFS[8][8]` table, `ExceptValues<float16, 3>`, `FPBits<float16>`, fenv helpers, casts, and multiply-add.

## Control Flow
The function checks explicit exceptions, handles NaNs and infinities, returns 1 for zero, saturates large positive inputs to zero or min subnormal depending on upward rounding, returns near 2 for large negative inputs, and otherwise evaluates erfc(|x|) on 1/2-wide intervals before reflecting negative results as `2 - erfc_abs`.

## Dependencies
Depends on float16 macros, `FEnvImpl`, `FPBits`, `cast`, `except_value_utils`, `multiply_add`, config, and optimization macros.

## Integration Points
Half complementary error-function backend, separate from but mathematically paired with `erff16.h`.

## Risks
Saturation and rounding-mode behavior for large positive inputs is delicate. Reflection for negative inputs can lose precision near 2, and exception table entries must be preserved.

## Test/Build Signals
Signals include float16 erfc tests, rounding-mode tests for large positive x, infinities/NaNs, zero, exception-table values, and sampled interval-boundary comparisons.
