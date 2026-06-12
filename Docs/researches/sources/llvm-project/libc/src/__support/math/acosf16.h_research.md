# Research: sources/llvm-project/libc/src/__support/math/acosf16.h

## Purpose
`acosf16.h` implements inline `math::acosf16(float16)` behind `LIBC_TYPES_HAS_FLOAT16`. It computes half-precision arccosine using float intermediates and returns a `float16`.

## Important APIs/Data Structures
The public API is `LIBC_INLINE constexpr float16 acosf16(float16 x)`. It defines local float constants for `pi/2` and `pi`, and, in accurate mode, an `ExceptValues<float16, 2>` table. It relies on `FPBits<float16>`, `fputil::cast`, `fputil::polyeval`, `multiply_add`, `sqrt`, and FP environment helpers.

## Control Flow
The function classifies the half input with raw bits. Inputs with `|x| > 1` produce NaN or propagate NaN, with signaling NaNs raising `FE_INVALID` and finite out-of-range values setting domain error. Exact `+1` returns `0`; exact `-1` returns `pi`. For `|x| <= 0.5`, zero returns `pi/2`, and other values use a degree-8 even approximation to compute `pi/2 - x * P(x^2)`. For `0.5 < |x| < 1`, it computes `u = (1 - |x|)/2`, evaluates `asin(sqrt(u))`, doubles it, and complements with `pi` for negative inputs.

## Dependencies
It is guarded by the float16 macro header and depends on FPUtil bit, cast, exception table, polynomial, FMA, sqrt, and fenv support.

## Integration Points
The CMake target is `acosf16`. It mirrors `asinf16` and `acospif16` polynomial structure for half-precision inverse trig functions and is only built when the platform exposes `float16`.

## Risks
Because the function is `constexpr`, dependencies and helper calls must remain constexpr-compatible where required. The half-precision exception table and polynomial coefficients are small but determine exact rounding behavior. The domain path must avoid silently accepting infinities.

## Test/Build Signals
Useful tests include exhaustive `float16` input sweeps, rounding-mode checks for exception-table entries, exact `+-0`, `+-1`, NaNs, infinities, and builds with `LIBC_TYPES_HAS_FLOAT16` disabled and enabled.
