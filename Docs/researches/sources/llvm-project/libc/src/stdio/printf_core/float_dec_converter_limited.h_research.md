# Research: sources/llvm-project/libc/src/stdio/printf_core/float_dec_converter_limited.h

## Purpose

`float_dec_converter_limited.h` provides a smaller decimal floating-point printf converter that computes at most 39 significant digits using a 320-bit dyadic intermediate. It is intended for lower-memory configurations where the larger decimal converter table strategy is undesirable.

## Important APIs/data structures

Key APIs and structures are `ConversionType`, `DigitsInput`, `DigitsOutput`, `convert_float_decimal_typed()`, `convert_float_dec_exp_typed()`, `convert_float_dec_auto_typed()`, `convert_float_outer()`, and the public `convert_float_decimal()`, `convert_float_dec_exp()`, and `convert_float_dec_auto()` wrappers. Constants `MAX_DIGITS` and `DF_BITS` define the digit and precision limit.

## Control flow

The converter normalizes the input mantissa/exponent, estimates decimal exponent ranges, computes one power-of-ten adjustment in `DyadicFloat`, generates a bounded digit string, rounds according to printf precision and current rounding mode, and emits fixed, exponent, or automatic notation with padding.

## Dependencies

It depends on C++ support algorithms and strings, `FPBits`, `DyadicFloat`, rounding mode helpers, integer formatting, libc assertions, printf core structures, the inf/nan converter, the writer, and inline memory copy.

## Integration points

It is an alternate implementation of the same decimal printf conversion surface used by `printf_core` for `%f`, `%e`, and `%g` families. Its outputs flow through `Writer<write_mode>` and the same public wrapper functions as the full converter.

## Risks

The explicit 39-digit limit means requested precision beyond that is padded with zeroes, so conformance relies on the documented IEEE 754 allowance. Risks include off-by-one exponent estimates, precision truncation near rounding boundaries, and format differences versus the full converter.

## Test/build signals

Build signals are configurations selecting this limited converter and compiling all write modes. Test signals include comparisons against expected outputs for binary32, binary64, and long double, plus high-precision requests that should pad rather than generate unbounded digits.
