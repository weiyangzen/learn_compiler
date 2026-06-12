# Research: sources/llvm-project/flang/lib/Decimal/binary-to-decimal.cpp

## Purpose

`binary-to-decimal.cpp` implements Flang's conversion from binary floating-point values into decimal digit strings. It handles finite values through `BigRadixFloatingPointNumber`, special values through direct `NaN`/`Inf` results, and optional shortest-representation minimization so a decimal string round-trips back to the same binary value.

## Important APIs and Data Structures

- `BigRadixFloatingPointNumber<PREC, LOG10RADIX>` stores a sign, decimal exponent, and large-radix digit vector used as the intermediate decimal integer.
- `BinaryFloatingPointNumber<PREC>` supplies sign, exponent, fraction, adjacency, infinity, NaN, and maximal-finite queries.
- `ConversionToDecimalResult` returns the character pointer, produced length, decimal exponent, and conversion flags.
- `ConvertToDecimal<PREC>()` is the templated public conversion entry for specific binary precisions.
- C ABI wrappers `ConvertFloatToDecimal`, `ConvertDoubleToDecimal`, and `ConvertLongDoubleToDecimal` expose runtime conversion for native C floating types.

## Control Flow

The constructor converts a finite binary number into a big-radix decimal representation by extracting the significand as an integer and eliminating the residual binary exponent with multiplications or divisions by powers of 2 and 5. `ConvertToDecimal()` emits digits using a two-digit lookup table, trims leading and trailing zeroes, computes the decimal exponent, and applies the requested maximum digit limit and rounding mode. If `Minimize` is requested, the wrapper converts adjacent binary values, derives the decimal interval that maps back to the original value, and shortens the representation with `Minimize()` before formatting.

## Dependencies

This file depends on `big-radix-floating-point.h` for multiprecision decimal operations, `flang/Decimal/decimal.h` for result structures and flags, and `BinaryFloatingPointNumber` behavior pulled in through the big-radix header. It also uses `<cfloat>` to select the long double wrapper based on `LDBL_MANT_DIG`.

## Integration Points

The templated instantiations cover binary precisions 8, 11, 24, 53, 64, and 113, matching Flang's supported real kinds and host/runtime formats. The extern "C" functions are runtime ABI boundaries used by decimal formatting clients outside this C++ namespace. The minimization path relies on `Previous()` and `Next()` from the binary representation, so any change to binary adjacency semantics directly affects printed decimal stability.

## Risks

The rounding logic must match Fortran modes for both digit-limited output and shortest representations; off-by-one errors around halfway cases can break round trips. Buffer sizing is strict and returns `Overflow` when too small, so callers must honor the required capacity. Long double support is conditional on host mantissa width, leaving unsupported host encodings without a wrapper. The minimization algorithm is especially sensitive around zero, maximal finite values, powers of two, and decimal interval endpoints.

## Test and Build Signals

Build signals include successful instantiation of all listed `ConvertToDecimal<PREC>` variants and whichever `ConvertLongDoubleToDecimal` branch matches the target. Useful tests are round-trip binary-to-decimal-to-binary checks for normal, subnormal, zero, infinities, NaNs, maximum finite values, tie cases under every rounding mode, buffer-too-small cases, `AlwaysSign`, and `Minimize` output length.
