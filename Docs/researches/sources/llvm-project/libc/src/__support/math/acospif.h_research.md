# Research: sources/llvm-project/libc/src/__support/math/acospif.h

## Purpose
`acospif.h` implements inline `math::acospif(float)`, returning `acos(x) / pi` for single-precision input. It uses double intermediates and shared float inverse-trig polynomial helpers.

## Important APIs/Data Structures
The public API is `LIBC_INLINE float acospif(float x)`. Important local structures include a `signed_result` lambda, `FPBits<float>`, and constants splitting `1/pi` into high and low parts. The polynomial source is `inv_trigf_utils_internal::asinpi_eval` and `ASINPI_COEFFS`.

## Control Flow
The function extracts sign and absolute value. For NaN or `|x| >= 1`, it propagates quiet NaNs, quiets signaling NaNs with invalid, returns `1` for `-1`, `0` for `+1`, and raises domain/invalid for finite out-of-range values. For `|x| <= 0.5`, it computes `0.5 - x * P(x^2)`. For `|x| > 0.5`, it uses `u = (1 - |x|)/2`, evaluates a compensated `asinpi(sqrt(u))`, and maps the positive side to `2*asinpi(sqrt(u))` and the negative side to `1 - that`.

## Dependencies
It depends on `inv_trigf_utils.h`, FP environment helpers, `FPBits`, `PolyEval`, `cast`, `multiply_add`, `sqrt`, and optimization macros.

## Integration Points
The CMake target is `acospif`. It shares polynomial coefficients and range reduction with `asinpif`, but returns the complementary scaled angle.

## Risks
The compensated split of `1/pi` is important for accuracy near `|x| > 0.5`. Domain handling uses `x_abs >= 1.0`, so exact endpoints and NaN paths must remain ordered correctly. Any changes to `inv_trigf_utils` coefficients affect this function directly.

## Test/Build Signals
Signals include accuracy tests for endpoints `-1`, `0`, `1`, values around `+-0.5`, NaNs, infinities, and finite out-of-range inputs. Compare against high-precision `acos(x)/pi`, especially near `x = 1` where results approach zero.
