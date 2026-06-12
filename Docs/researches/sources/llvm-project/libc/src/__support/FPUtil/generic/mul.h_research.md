# Research: sources/llvm-project/libc/src/__support/FPUtil/generic/mul.h

## Purpose
Provides a generic IEEE-754 multiplication helper `fputil::generic::mul<OutType, InType>` for floating point types where the output is no wider than the input. It handles special values and performs normal multiplication through dyadic arithmetic.

## Important APIs/Data Structures
The exported API is the templated `mul` function. It uses `FPBits` for bit-level classification, `DyadicFloat` sized to hold a two-significand product, `quick_mul` for dyadic multiplication, and fenv/errno helpers for exceptional cases.

## Control Flow
The function classifies operands, determines the result sign, and handles NaNs, signaling NaNs, infinities, zeros, and invalid `inf * 0`. For ordinary finite nonzero operands it creates dyadic values, multiplies them, and converts the result to `OutType` with exception-aware rounding.

## Dependencies
Dependencies include errno/fenv macros, `BasicOperations`, `FEnvImpl`, `FPBits`, `dyadic_float`, libc bit/type-trait helpers, and config/optimization macros.

## Integration Points
This is the generic multiplication backend for libc floating point math and can serve code paths where hardware multiplication is unavailable, unsuitable, or where a controlled conversion path is needed.

## Risks
Invalid operation handling must remain aligned with libm expectations, especially errno for `inf * 0`. NaN payload truncation depends on input/output fraction lengths. Precision depends on the chosen dyadic width `bit_ceil(2 * SIG_LEN)`, so changes to supported formats need validation.

## Test/Build Signals
Useful tests include signed zero products, overflow and underflow with FE flags, inexact products, NaN payload propagation, signaling NaN invalid exceptions, infinities, and all rounding modes when converting to a narrower output type.
