# Research: sources/llvm-project/libc/src/stdio/scanf_core/converter_utils.h

## Purpose

`converter_utils.h` provides assignment helpers shared by scanf converters. It writes parsed integer and floating values into the caller output pointer according to length modifiers.

## Important APIs/data structures

Important APIs are `write_int_with_length(uintmax_t, const FormatSection &)` and `write_float_with_length(char *, const FormatSection &)`. They consume `FormatSection::length_modifier`, `flags`, and `output_ptr`.

## Control flow

The helpers first honor `NO_WRITE` suppression, then cast the output pointer to the correct destination type. Integer writes cover character, short, int, long, long long, `intmax_t`, `size_t`, and `ptrdiff_t` families. Float writes parse through string-to-float support and store float, double, or long double.

## Dependencies

Dependencies include ctype helpers, scanf core structs, and string-to-float support.

## Integration points

Integer, float, pointer, and `%n` converters rely on these helpers to centralize assignment semantics after input text has been parsed.

## Risks

Risks include undefined behavior from mismatched caller pointer types, truncation on overflow, `NO_WRITE` handling, and string-to-float conversion differences for long double.

## Test/build signals

Build signals are converter target compilation. Test signals include every length modifier, assignment suppression, integer overflow saturation from callers, and float storage for `%f`, `%lf`, and `%Lf`.
