# Research: sources/llvm-project/libc/src/__support/math/atanhf16.h

## Purpose
Implements `math::atanhf16(float16 x)` including a local float log evaluator and half-specific exception handling.

## Important APIs/Data Structures
Exports `LIBC_INLINE constexpr float16 atanhf16(float16 x)` plus internal `log_eval_f(float x)`. Important data includes `ONE_OVER_F_FLOAT[128]`, `LOG_F_FLOAT[128]`, polynomial coefficients for log(1+dx), and `ExceptValues<float16, 1>`.

## Control Flow
The internal log evaluator decomposes the float argument by exponent and table index, approximates log with table constants plus a minimax polynomial. `atanhf16` handles NaN/domain cases, |x|=1 divide-by-zero, |x|>1 invalid, exception-table values, tiny inputs via identity/odd polynomial, and larger inputs via `0.5 * log_eval_f((x+1)/(x-1))`.

## Dependencies
Depends on float16 macros, `FEnvImpl`, `FPBits`, `PolyEval`, `cast`, `except_value_utils`, `multiply_add`, config, and optimization macros.

## Integration Points
Self-contained half atanh backend that avoids depending on the float `atanhf.h` log helper. It integrates with fputil exception and rounding helpers.

## Risks
The formula for larger inputs is sign-sensitive and easy to disturb; table index/exponent logic in `log_eval_f` affects many results. Domain fenv behavior must remain exact.

## Test/Build Signals
Signals include float16 exhaustive or broad sampling, fenv/errno domain tests, exception table checks, log table boundary tests, and NaN signaling checks.
