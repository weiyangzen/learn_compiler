# Research: sources/llvm-project/libc/src/stdio/printf_core/ptr_converter.h

## Purpose

`ptr_converter.h` implements printf pointer formatting for `%p`.

## Important APIs/data structures

The main API is `convert_pointer(Writer<write_mode> *, const FormatSection &)`. It constructs a modified `FormatSection` and delegates to either `convert_string()` for null pointers or `convert_int()` for non-null addresses.

## Control flow

For a null pointer, it formats the literal `(nullptr)` as a string using the caller flags and width. For a non-null pointer, it converts the address to `uintptr_t`, sets hexadecimal lowercase conversion, forces alternate form, uses the `t` length modifier, and reuses integer formatting.

## Dependencies

Dependencies include printf core structures, integer conversion, string conversion, and writer support.

## Integration points

It is selected by the printf converter dispatch for `%p` and also aligns with scanf pointer parsing, which recognizes `(nullptr)`.

## Risks

Risks include platform pointer-width assumptions, null-pointer spelling compatibility with other libc implementations, and interaction between caller flags and delegated integer/string conversion.

## Test/build signals

Build signals are printf-core compilation on different pointer widths. Test signals include null pointers, non-null pointer prefix/digits, width, left justification, and precision interactions inherited from delegated converters.
