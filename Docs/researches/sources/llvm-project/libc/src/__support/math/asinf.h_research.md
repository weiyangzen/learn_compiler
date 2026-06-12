# Research: sources/llvm-project/libc/src/__support/math/asinf.h

## Purpose
`asinf.h` implements inline single-precision `math::asinf(float)`. It uses double intermediates, range reduction, and shared inverse-trig float polynomials.

## Important APIs/Data Structures
The main API is `LIBC_INLINE float asinf(float x)`. It uses `FPBits<float>`, `inv_trigf_utils_internal::asin_eval`, `multiply_add`, `sqrt`, and CPU FMA feature macros for tiny-input rounding.

## Control Flow
For inputs below a bit threshold slightly above `0.5`, very small values return `fma(x, 2^-25, x)` or a double equivalent, and other values compute `x + x^3 * P(x^2)`. Inputs with `|x| > 1` quiet signaling NaNs, propagate domain invalid for finite/inf out-of-range values, and return quiet NaN. For `0.5-ish <= |x| <= 1`, it evaluates the identity `asin(x) = sign(x) * (pi/2 - 2*asin(sqrt((1-|x|)/2)))` using constants arranged to minimize cancellation.

## Dependencies
It depends on `inv_trigf_utils.h`, FP environment support, `FPBits`, exception-value utilities, multiply-add, sqrt, config and optimization macros, and CPU FMA feature macros.

## Integration Points
The CMake target is `asinf`. It shares the float inverse-trig polynomial infrastructure with `acosf`, `asinpif`, and `acospif`.

## Risks
The "0.5-ish" threshold is accuracy-driven, not just a mathematical boundary. Tiny-input rounding differs by target FMA support. Domain behavior for NaNs and infinities must match public libm expectations.

## Test/Build Signals
Signals include exhaustive float testing if feasible, high-precision comparisons near the threshold `0x3f04471d`, tiny inputs under all rounding modes, endpoints `+-1`, NaN/infinity handling, and FMA/non-FMA builds.
