# Research: sources/llvm-project/libc/src/__support/FPUtil/generic/sqrt.h

## Purpose
Implements a generic correctly rounded IEEE-754 square root for floating point inputs and outputs, with a special dispatch to the x86 80-bit long double implementation when that format is active.

## Important APIs/Data Structures
The primary API is `fputil::sqrt<OutType, InType>`. Supporting pieces include `internal::SpecialLongDouble`, `internal::normalize`, `FPBits`, `DyadicFloat`, `cast`, and `UInt128` handling for float128 long double storage.

## Control Flow
The function first diverts x86 float80 long double to `x86::sqrt`. For ordinary IEEE formats it returns `x` for positive infinity, zero, and NaN, returns quiet NaN for negative finite values and negative infinity, normalizes subnormals, makes the exponent even, and runs a shift-and-add square-root recurrence over the mantissa. One extra iteration creates round and sticky bits, then `DyadicFloat::as` performs final rounding and exception signaling.

## Dependencies
It depends on `FPBits`, `FEnvImpl`, `cast`, `dyadic_float`, `uint128`, fenv macros, common/config macros, and conditionally `sqrt_80_bit_long_double.h`.

## Integration Points
This is the portable base implementation included by `FPUtil/sqrt.h` and target-specific sqrt headers. Hardware or builtin specializations override it for supported architectures.

## Risks
The algorithm assumes the square-root result is normal after exponent adjustment. Negative inputs return NaN but this file itself does not explicitly raise FE_INVALID in that branch. Subnormal normalization differs for long double formats and must match `FPBits` layout. The TODO notes the iteration count may be higher than necessary, which is a performance concern rather than a correctness issue.

## Test/Build Signals
Tests should cover zeros with sign preservation, NaNs, infinities, negative inputs, subnormals, exact roots, halfway rounding cases, float128 long double normalization, and all rounding modes. Builds should validate both generic-only and target-specialized include paths.
