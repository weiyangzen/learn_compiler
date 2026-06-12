# Research: sources/llvm-project/libc/src/__support/math/coshf16.h

## Purpose
Implements `math::coshf16(float16 x)` with half-specific exception tables and shared half exponential utilities.

## Important APIs/Data Structures
Exports `LIBC_INLINE constexpr float16 coshf16(float16 x)`. It uses positive and negative `ExceptValues` tables, `FPBits<float16>`, `quick_get_round`, and `eval_sinh_or_cosh<false>`.

## Control Flow
It classifies overflow and NaN/Inf cases first, returning infinity or max normal based on rounding mode. Then it applies sign-specific exception tables and delegates normal finite inputs to the half exp utility evaluator for cosh.

## Dependencies
Depends on float16 macros, `expxf16_utils.h`, `FEnvImpl`, `FPBits`, `except_value_utils`, `rounding_mode`, config, and optimization macros.

## Integration Points
Half-precision cosh backend sharing implementation with half sinh/exp support through `expxf16_utils.h`.

## Risks
Rounding-mode overflow behavior, exception-table asymmetry between positive and negative encodings, and NaN quieting are primary risks.

## Test/Build Signals
Signals include float16 builds, overflow boundary tests for all rounding modes, exception-table inputs, NaNs/Infs, and normal-range reference comparisons.
