# Research: sources/llvm-project/libc/src/stdio/printf_core/float_hex_converter.h

## Purpose

`float_hex_converter.h` implements hexadecimal floating-point printf formatting for `%a` and `%A`, including exponent notation, rounding, sign handling, width, and alternate form.

## Important APIs/data structures

The central API is `convert_float_hex_exp(Writer<write_mode> *, const FormatSection &)`. It uses `FPBits` storage types, mantissa buffers, exponent buffers, rounding mode inspection, and `convert_inf_nan()` for non-finite values.

## Control flow

The function extracts sign, explicit exponent, explicit mantissa, and fraction size from `double` or `long double`. It rounds the mantissa to requested precision, adjusts exponent on carry, formats the hexadecimal mantissa and decimal binary exponent, then writes padding, sign, `0x`/`0X`, digits, point, exponent marker, and exponent digits in the required order.

## Dependencies

Dependencies include `FPBits`, rounding mode support, ctype helpers for case conversion, printf converter utilities, printf core structures, the inf/nan converter, and the writer.

## Integration points

The converter is selected by printf conversion dispatch for `%a`/`%A` and may also be used for long-double decimal conversions under `LIBC_COPT_PRINTF_HEX_LONG_DOUBLE`. It integrates with `FormatSection` flags and `Writer` buffering.

## Risks

Risks include mantissa-length assumptions for nonstandard long doubles, rounding carry into the exponent, precision zero and alternate-form point rules, and uppercase/lowercase consistency for `%A`.

## Test/build signals

Build signals include float-enabled printf builds for double and long-double targets. Test signals include `%a`/`%A` for zero, subnormals, powers of two, rounded mantissas, non-finite values, width, precision, alternate form, and directed rounding modes.
