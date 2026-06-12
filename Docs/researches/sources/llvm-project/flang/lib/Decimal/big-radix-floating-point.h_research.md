# Research: sources/llvm-project/flang/lib/Decimal/big-radix-floating-point.h

## Purpose
Defines `BigRadixFloatingPointNumber`, an internal multiple-precision decimal helper for converting between binary floating-point formats and decimal strings. It is not a general big-number library; operations are limited to conversion needs.

## Important APIs/Data Structures
`TenToThe` computes powers of ten. `BigRadixFloatingPointNumber<PREC, LOG10RADIX>` stores little-endian base-10^N digits, a signed decimal exponent, sign, digit limit, and rounding mode. Public APIs construct from rounding or binary `Real`, reset to zero, test integer-ness, convert to binary, parse and convert from character ranges, convert to decimal buffers, minimize emitted digits, and dump for debugging.

## Control Flow
Conversion support normalizes by removing leading/trailing zero digit groups, divides by powers of two or small divisors, multiplies by small constants, adds carry, decrements, rounds by losing least significant digits, parses recognized numeric text, and creates raw binary encodings for sign, infinity, NaN, and huge values.

## Dependencies
Depends on Flang common bit utilities, `uint128`, decimal binary floating-point definitions, decimal result/rounding types, fixed-width integers, limits, and type traits.

## Integration Points
Included by decimal conversion implementation files built into `FortranDecimal`. It bridges `BinaryFloatingPointNumber<PREC>` and decimal parsing/formatting APIs.

## Risks
Precision limits, carry propagation, subnormal boundaries, x87 80-bit special encodings, and rounding modes are high-risk. The radix constraints require `LOG10RADIX` values that fit digit arithmetic assumptions.

## Test/Build Signals
Decimal conversion tests should cover normal/subnormal numbers, zero, signed values, infinities, quiet/signaling NaNs, rounding modes, inexact parsing, shortest-roundtrip minimization, overflow/underflow, and both supported radix sizes.
