# Research: sources/llvm-project/libc/src/__support/math/acoshf.h

## Purpose
`acoshf.h` implements inline single-precision `math::acoshf(float)`. It computes inverse hyperbolic cosine using `log_eval` from `acoshf_utils.h` and double intermediates.

## Important APIs/Data Structures
The public API is `LIBC_INLINE float acoshf(float x)`. It uses `FPBits<float>` for classification, `fputil::sqrt<double>`, `fputil::multiply_add`, `fputil::round_result_slightly_up/down` for hard cases, and `acoshf_internal::log_eval`.

## Control Flow
Inputs `x <= 1` return `0` at exactly `1` and otherwise raise domain/invalid and return quiet NaN. For `x >= 2^12`, the function handles infinities and NaNs first, then uses `acosh(x) ~= log(2x) - 1/(2x)^2` through `x <= 2^26`, with exception-table corrections for hard inputs. For larger finite inputs it returns `log_eval(2x)`, again with selected hard-case corrections. For `1 < x < 2^12`, it computes `log(x + sqrt(x*x - 1))`.

## Dependencies
The header depends on `acoshf_utils.h`, FP environment support, `FPBits`, exception-value helpers, `multiply_add`, `sqrt`, config macros, and optimization macros.

## Integration Points
The CMake target is `acoshf`. The shared `log_eval` dependency couples it to `asinhf` and the half-precision hyperbolic headers.

## Risks
Large-input approximation and hard-coded exceptions are tightly coupled to float rounding. The `x <= 1` branch also catches negative NaNs by comparison semantics only after `FPBits` is built, so NaN behavior must be tested carefully. Non-FMA builds have additional exceptional cases.

## Test/Build Signals
Useful signals include tests around `x = 1`, just below and above `1`, thresholds `2^12` and `2^26`, infinities, signaling NaNs, and the explicit hexadecimal exception cases. Build both accurate and skip-accurate-pass modes.
