# Research: sources/llvm-project/libc/src/__support/math/acospif16.h

## Purpose
`acospif16.h` implements inline `math::acospif16(float16)` behind the float16 type guard. It computes `acos(x) / pi` for half-precision inputs using float intermediates.

## Important APIs/Data Structures
The API is `LIBC_INLINE constexpr float16 acospif16(float16 x)`. It uses `FPBits<float16>`, a local five-term float coefficient table for `asin(x)/(pi*x)`, `fputil::polyeval`, `fputil::sqrt`, `fputil::multiply_add`, and `fputil::cast`.

## Control Flow
Inputs with `|x| > 1` either propagate/quiet NaNs or raise domain/invalid and return quiet NaN. Exact `+1` returns `0`, and exact `-1` returns `1`. For `|x| <= 0.5`, it evaluates `0.5 - x * P(x^2)`, returning `0.5` for zero. For `0.5 < |x| < 1`, it computes `u = (1 - |x|)/2`, evaluates `asinpi(sqrt(u))`, doubles it for positive inputs, and complements from `1` for negative inputs.

## Dependencies
It is conditionally compiled by `LIBC_TYPES_HAS_FLOAT16` and depends on FP environment support, `FPBits`, `PolyEval`, cast, multiply-add, sqrt, and optimization macros.

## Integration Points
The CMake target is `acospif16`. It parallels `asinpif16` and the unscaled `acosf16` implementation.

## Risks
The local polynomial table is independent from the float shared helper, so coefficient drift between half and float implementations is possible. The endpoint return values are exact and should not be replaced with approximate formulas. The comment typo "devided" is harmless but indicates this file should be reviewed carefully for mathematical wording.

## Test/Build Signals
Use exhaustive half-precision tests, with special focus near `x = 1`, `x = -1`, `|x| = 0.5`, signed zero, NaNs, infinities, and finite values outside the domain. Build with float16 support enabled.
