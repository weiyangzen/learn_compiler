# Research: sources/llvm-project/libc/src/__support/math/acosf.h

## Purpose
`acosf.h` implements inline single-precision `math::acosf(float)`. It uses double intermediates and shared inverse-trig float utilities to produce accurate float results with special rounding exceptions when the accurate pass is enabled.

## Important APIs/Data Structures
The main API is `LIBC_INLINE float acosf(float x)`. The file defines `acosf_internal::ACOSF_EXCEPTS`, an `fputil::ExceptValues<float, 4>` table for known hard-to-round inputs when `LIBC_MATH_HAS_SKIP_ACCURATE_PASS` is not set. It uses `FPBits<float>`, `inv_trigf_utils_internal::asin_eval`, constants such as `M_MATH_PI_2` and `M_MATH_PI`, and FP exception helpers.

## Control Flow
The function extracts raw float bits, absolute value, and sign. For `|x| <= 0.5`, it has a tiny-input approximation around `pi/2 - x - x^3/6`, then a general polynomial path for `pi/2 - x * P(x^2)`. For `|x| >= 1`, it returns `0` or rounded `pi` at `+-1`, handles signaling NaN, sets domain errors for finite out-of-range input, and returns NaN. For `0.5 < |x| < 1`, it computes `u = (1 - |x|) / 2`, evaluates `2 * sqrt(u) * P(u)`, and applies `pi - r` for negative inputs.

## Dependencies
The header depends on `inv_trigf_utils.h`, FP environment support, `FPBits`, exception-value utilities, `multiply_add`, `sqrt`, and optimization/config macros.

## Integration Points
The CMake target is `acosf`. It integrates with the shared float inverse-trig kernel used by `asinf`, `asinpif`, and `acospif`.

## Risks
The exceptional table is part of the accuracy contract and can be invalidated by coefficient or rounding changes. Boundary cases at `|x| = 0.5` and `|x| = 1` are sensitive to bit comparisons. NaN handling must distinguish signaling and quiet NaNs.

## Test/Build Signals
Signals include float accuracy tests across the domain, directed tests for the four exception-table inputs, rounding-mode tests for `x = -1`, and invalid-domain tests for infinities and finite `|x| > 1`.
