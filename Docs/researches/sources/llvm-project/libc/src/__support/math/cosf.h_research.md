# Research: sources/llvm-project/libc/src/__support/math/cosf.h

## Purpose
Implements float `math::cosf(float x)`, with a compact float-eval path under selected build flags and a default table/range-reduction implementation otherwise.

## Important APIs/Data Structures
Exports `LIBC_INLINE float cosf(float x)`. The default path uses `sincosf_utils_internal`, `ExceptValues<float, 6>`, `FPBits<float>`, and sine/cosine table helpers; the alternate path delegates to `sincosf_float_eval::sincosf_eval<false>`.

## Control Flow
Default flow handles tiny values with a 1 - epsilon correction, checks exceptional rounded cases, handles infinities/NaNs, performs range reduction to k*pi/32, evaluates sin/cos polynomials for the remainder, combines table terms, and returns float. The compact path defers the whole algorithm to `sincosf_float_eval`.

## Dependencies
Depends on `FEnvImpl`, `FPBits`, `except_value_utils`, `multiply_add`, config/optimization macros, CPU FMA feature macros, and either `sincosf_float_eval.h` or `sincosf_utils.h` depending on build flags.

## Integration Points
This is the float cos backend and shares sincosf range reduction/tables with `sinf`-style support outside this work item. Build flags decide which implementation body is compiled.

## Risks
Risks include exceptional value table drift, tiny-input rounding, FMA conditional behavior, and matching the alternate compact implementation behavior.

## Test/Build Signals
Signals include float cos exhaustive/sampled ULP tests, exact exceptional inputs, NaN/Inf checks, tiny input rounding, and both default and compact build modes.
