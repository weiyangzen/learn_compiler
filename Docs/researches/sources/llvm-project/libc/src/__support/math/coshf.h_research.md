# Research: sources/llvm-project/libc/src/__support/math/coshf.h

## Purpose
Implements `math::coshf(float x)` using shared sinh/cosh exponential evaluation helpers.

## Important APIs/Data Structures
Exports `LIBC_INLINE float coshf(float x)`. It uses `sinhfcoshf_internal::exp_pm_eval<false>`, `FPBits<float>`, and rounding-mode helpers.

## Control Flow
The function classifies very small and overflow-range values. Tiny inputs return `1.0f + x`; NaNs/Infs return `x + inf`; finite overflow inputs return max normal for downward/toward-zero rounding and infinity otherwise after raising overflow/inexact. Normal inputs delegate to `exp_pm_eval<false>`.

## Dependencies
Depends on `sinhfcoshf_utils.h`, `FEnvImpl`, `FPBits`, `rounding_mode`, config, and optimization macros.

## Integration Points
This is the float hyperbolic cosine backend and shares the exp-plus-minus evaluator with sinh/cosh support.

## Risks
Overflow threshold and rounding-mode behavior are sensitive. Tiny `1+x` behavior also intentionally raises inexact depending on x.

## Test/Build Signals
Signals include rounding-mode tests near overflow, NaN/Inf tests, tiny input tests, and comparison against high-precision cosh for normal range.
