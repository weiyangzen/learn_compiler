# Research: sources/llvm-project/flang/lib/Decimal/decimal-to-binary.cpp

## Purpose

`decimal-to-binary.cpp` parses decimal floating-point text and converts it into Flang binary floating-point values. It handles ordinary decimal syntax, exponent fields, NaN and infinity spellings, overflow and underflow, and rounding into a target binary precision.

## Important APIs and Data Structures

- `BigRadixFloatingPointNumber<PREC, LOG10RADIX>::ParseNumber()` reads sign, significand digits, decimal point, exponent suffixes, and trims excess digits.
- `LoseLeastSignificantDigit()` drops a radix digit with mode-dependent rounding.
- `IntermediateFloat<PREC>` is a local unrounded binary accumulator with integer significand, signed binary exponent, and guard/round/sticky bits.
- `RoundOverflowToHuge()` decides when overflow returns the largest finite value rather than infinity.
- `ConvertToBinary<PREC>()` is the templated conversion entry.
- C ABI wrappers `ConvertDecimalToFloat`, `ConvertDecimalToDouble`, and `ConvertDecimalToLongDouble` write native binary results via `memcpy`.

## Control Flow

Parsing skips leading spaces, consumes optional sign, integer and fractional digits, trims trailing zeroes, truncates excessive precision while marking inexactness, and then applies an optional exponent field. Conversion normalizes the big decimal integer, shifts the decimal point, rejects absurd exponents early as underflow or overflow, and then repeatedly scales by powers of 2 and 5 until the top decimal digit can seed `IntermediateFloat`. The converter shifts in binary bits until the significand is full, collects guard bits, and lets `IntermediateFloat::ToBinary()` normalize, round, classify subnormal/overflow cases, and construct the raw binary encoding.

## Dependencies

The implementation depends on `big-radix-floating-point.h`, `flang/Decimal/binary-floating-point.h`, and `flang/Decimal/decimal.h` for the decimal and binary number models. It also uses Flang common bit helpers, runtime freestanding character utilities for case folding, and standard `<cstring>` for ABI-safe native floating result copies.

## Integration Points

Templated instantiations cover precisions 8, 11, 24, 53, 64, and 113 for compiler/runtime real kinds. The extern "C" wrappers are runtime-facing entry points for decimal input. `ConvertToBinary()` is also the inverse expected by `binary-to-decimal.cpp` minimization, so consistency between these files is a core round-trip contract.

## Risks

Decimal parsing intentionally accepts `e/E`, `d/D`, and `q/Q` exponent markers and special values, so parser changes can affect source compatibility. The `ConvertDecimalToLongDouble` wrapper currently uses precision 64 unconditionally, which is correct only for x87-style long double and may be wrong on targets with 113-bit long double unless guarded elsewhere. Overflow-to-huge behavior follows Fortran interpretation and can surprise users expecting IEEE infinity. Truncation of excess decimal digits must preserve inexact flags or constant folding diagnostics can become misleading.

## Test and Build Signals

Build signals include successful compilation of all explicit template instantiations and runtime ABI wrappers. Strong tests include decimal literals at exact halfway values, large positive and negative exponents, all rounding modes, subnormal boundaries, overflow to huge versus infinity, `NaN(...)`, `Inf` and `Infinity`, invalid inputs, signed zero, precision-specific round trips, and host long double behavior.
