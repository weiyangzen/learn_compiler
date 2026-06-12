# Research: sources/llvm-project/libc/src/__support/math/sinhf.h

## Purpose
`sinhf.h` implements the single-precision hyperbolic sine function `math::sinhf(float x)`. It combines small-input polynomial handling, overflow behavior, and a shared exponential-plus/minus evaluator for the main range.

## Important APIs/Data Structures
The public API is `LIBC_INLINE float sinhf(float x)`. It uses `FPBits<float>` for classification and `sinhfcoshf_internal::exp_pm_eval<true>` for the main computation. A small exceptional input is handled when the accurate pass is active.

## Control Flow
For `|x| <= 0.078125`, it returns signed zero or tiny approximations, then a minimax polynomial correction for small finite inputs. For `|x| >= 90` or special values, it handles NaN, infinity, rounding-directed overflow saturation, errno, and exception flags. The remaining range computes `(e^x - e^-x)/2` through the shared utility.

## Dependencies
Dependencies include `sinhfcoshf_utils.h`, fenv support, `FPBits`, rounding-mode helpers, config, and optimization macros.

## Integration Points
It shares its main exponential decomposition with cosh-like code through `sinhfcoshf_utils.h`. It uses libc fenv and errno hooks for overflow and invalid special values.

## Risks
Overflow return values depend on rounding mode and sign. The small-input polynomial and exceptional exact case are accuracy-sensitive. Changes in `exp_pm_eval` affect both sinh and cosh style functions.

## Test/Build Signals
Build signals are primarily compile-time: the header must remain inline, namespace-correct, and compatible with the macro gates visible in the file. Runtime confidence should come from libc math conformance tests for normal values, signed zeros, infinities, NaNs, exception flags, errno behavior, and all active rounding modes. Tests should cover tiny inputs, the small polynomial interval, overflow threshold behavior under all rounding modes, NaNs/infinities, and comparison to high-precision references in the main range.
