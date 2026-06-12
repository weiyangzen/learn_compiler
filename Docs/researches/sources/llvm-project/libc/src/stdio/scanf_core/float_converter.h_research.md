# Research: sources/llvm-project/libc/src/stdio/scanf_core/float_converter.h

## Purpose

`float_converter.h` parses scanf floating-point conversions `%a`, `%e`, `%f`, and `%g` families from a generic reader.

## Important APIs/data structures

The main API is `convert_float(Reader<T> *, const FormatSection &)`. It uses `CharVector` to accumulate input, `write_float_with_length()` for assignment, and supports infinity, NaN, decimal, and hexadecimal forms.

## Control flow

The converter consumes an optional sign, recognizes `inf`/`infinity` and `nan`, detects hexadecimal input through `0x`, reads digits and one decimal point, optionally reads a base-specific exponent (`e` or `p`) with sign and digits, ungets the first unused character, rejects inputs with no digits, and stores the parsed value.

## Dependencies

Dependencies include limits, dynamic char vector storage, ctype helpers, scanf converter utilities, core structs, and reader abstraction.

## Integration points

It is selected by scanf converter dispatch for all float conversion letters unless float support is disabled.

## Risks

Risks include allocation failure while accumulating text, strict exponent matching that may differ from other libc behavior, single-character rollback, max-width boundary handling, and accepting all float syntax regardless of specific conversion letter.

## Test/build signals

Build signals are float-enabled scanf builds. Test signals include decimal and hexadecimal floats, infinities, NaNs, signs, width limits, malformed exponents, assignment suppression, and length modifiers.
