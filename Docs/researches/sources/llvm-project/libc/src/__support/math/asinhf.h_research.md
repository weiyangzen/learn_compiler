# Research: sources/llvm-project/libc/src/__support/math/asinhf.h

## Purpose
`asinhf.h` implements inline single-precision `math::asinhf(float)`. It computes inverse hyperbolic sine using a small-input polynomial and the shared `log_eval` helper for larger magnitudes.

## Important APIs/Data Structures
The public API is `LIBC_INLINE float asinhf(float x)`. It uses `FPBits<float>`, `acoshf_internal::log_eval`, local polynomial coefficients for `asinh(x)/x`, `fputil::polyeval`, `multiply_add`, `sqrt`, and rounding adjustment lambdas for selected hard cases.

## Control Flow
For `|x| <= 2^-3`, extremely small values return `x` or `x - x^3/6`, while the rest use a minimax odd polynomial. For larger finite values, it records the sign and absolute value. In accurate mode, values `|x| >= 2^24` approximate `sign(x) * log(2|x|)` with many exception-case corrections; smaller large values also have selected corrections. Skip-accurate mode only handles NaN/infinity specially. The general path computes `sign(x) * log(|x| + sqrt(|x|^2 + 1))`.

## Dependencies
It depends on `acoshf_utils.h`, `FPBits`, `PolyEval`, `multiply_add`, `sqrt`, config, and optimization macros.

## Integration Points
The CMake target is `asinhf`. It shares `log_eval` and large-input exception patterns with `acoshf`, including some identical hexadecimal hard cases.

## Risks
The branch at `2^-3` and the many hard-coded exception cases are accuracy-critical. Sign handling is separate from absolute-value computation, so NaN and signed-infinity behavior must stay explicit. Non-FMA builds add extra exception cases.

## Test/Build Signals
Signals include tests near zero, near `2^-3`, large finite inputs above `2^24`, all listed hard cases, positive and negative signs, infinities, signaling NaNs, and builds with accurate-pass and skip-accurate-pass settings.
