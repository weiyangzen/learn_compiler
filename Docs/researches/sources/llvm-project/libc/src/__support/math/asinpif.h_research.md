# Research: sources/llvm-project/libc/src/__support/math/asinpif.h

## Purpose
`asinpif.h` implements inline `math::asinpif(float)`, returning `asin(x) / pi` for float inputs. It uses double intermediates and the shared float inverse-trig `asinpi` polynomial.

## Important APIs/Data Structures
The public API is `LIBC_INLINE float asinpif(float x)`. Important elements include `FPBits<float>`, a `signed_result` lambda, split `1/pi` constants, `inv_trigf_utils_internal::ASINPI_COEFFS`, and `inv_trigf_utils_internal::asinpi_eval`.

## Control Flow
For `|x| > 1`, it propagates quiet NaN, quiets signaling NaN with invalid, and raises domain/invalid for finite out-of-range inputs. For `|x| <= 0.5`, it computes `x * (c0 + x^2 * P1(x^2))`. For `|x| > 0.5`, it computes `u = (1 - |x|)/2`, evaluates a compensated expression for `0.5 - 2*sqrt(u)*P(u)`, and reapplies the original sign.

## Dependencies
It depends on `inv_trigf_utils.h`, FP environment support, `FPBits`, `PolyEval`, cast, exception-value utilities, multiply-add, sqrt, and optimization macros.

## Integration Points
The CMake target is `asinpif`. It is the scaled counterpart of `asinf` and shares much of the `|x| > 0.5` structure with `acospif`.

## Risks
The high/low `1/pi` split and `C0_MINUS_1OVERPI` compensation are accuracy-sensitive. Unlike `asinf`, exact `+-1` flows through the reduced formula rather than a dedicated endpoint branch, so endpoint accuracy must be tested explicitly. NaN and domain branches occur before range reduction.

## Test/Build Signals
Signals include comparisons with high-precision `asin(x)/pi`, endpoint tests for `+-1`, near-domain values, NaNs, infinities, finite `|x| > 1`, and values around `|x| = 0.5`.
