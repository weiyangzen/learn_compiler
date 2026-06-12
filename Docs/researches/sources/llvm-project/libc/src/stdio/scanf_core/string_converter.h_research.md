# Research: sources/llvm-project/libc/src/stdio/scanf_core/string_converter.h

## Purpose

`string_converter.h` implements scanf `%s`, `%c`, and `%[` conversions over a generic reader.

## Important APIs/data structures

The main API is `convert_string(Reader<T> *, const FormatSection &)`. It uses `FormatSection::max_width`, `conv_name`, `scan_set`, `NO_WRITE`, and `output_ptr`.

## Control flow

The converter chooses a default width of 1 for `%c` and unlimited for `%s`/`%[`, reads until width, NUL, whitespace, or scan-set rejection, writes characters unless assignment is suppressed, ungets the first unused character, null-terminates `%s` and `%[`, and fails if no characters were consumed.

## Dependencies

Dependencies include limits, ctype helpers, scanf core structs, and reader abstraction.

## Integration points

It is selected by converter dispatch for string, character, and bracket conversions after any required leading whitespace handling.

## Risks

Risks include caller buffer size responsibility, null termination writing one byte past field width for strings by design, signed char indexing into scan sets, and assignment suppression interactions.

## Test/build signals

Build signals are scanf converter compilation. Test signals include `%s`, `%c`, scansets, inverted scansets, widths, zero consumed failures, and suppressed assignments.
