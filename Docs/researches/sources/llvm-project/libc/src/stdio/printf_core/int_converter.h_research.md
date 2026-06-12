# Research: sources/llvm-project/libc/src/stdio/printf_core/int_converter.h

## Purpose

`int_converter.h` implements printf integer formatting for signed decimal, unsigned decimal, octal, hexadecimal, and binary conversions.

## Important APIs/data structures

Important APIs are `convert_int()`, `details::num_to_strview()`, `details::num_buf_size()`, and formatter aliases for hex, octal, decimal, and binary integer-to-string conversion. It consumes `FormatSection` flags, length modifiers, precision, width, and raw integer value.

## Control flow

The converter determines signedness, normalizes negative signed values, applies the requested length modifier, converts digits to the requested radix and case, computes sign or alternate-form prefix, calculates zero and space padding, handles precision-zero suppression and octal alternate form, then writes pieces in left- or right-justified order.

## Dependencies

Dependencies include integer-to-string support, ctype helpers, spans/string views, printf converter utilities, printf core structures, and `Writer`.

## Integration points

It is selected for `%d`, `%i`, `%u`, `%o`, `%x`, `%X`, `%b`, and `%B`, and is reused by pointer and strerror alternate-form conversion paths.

## Risks

Risks include sign-extension assumptions, length-modifier truncation, precision and `0` flag precedence, alternate-form edge cases for zero, and binary conversion compatibility with nonstandard `%b`/`%B` behavior.

## Test/build signals

Build signals are successful printf-core builds across integer widths. Test signals include every integer conversion, flags, width, precision, length modifiers, zero values, negative minima, and alternate forms.
