# Research: sources/llvm-project/libc/src/stdio/printf_core/string_converter.h

## Purpose

`string_converter.h` implements printf string conversion for `%s`, including optional wide-string conversion when wide support is enabled.

## Important APIs/data structures

Important APIs are `convert_string()`, `char_writer()`, and `wchar_writer()`. They use `FormatSection` precision, width, left-justification, null-pointer handling, and `Writer<write_mode>`.

## Control flow

The narrow path substitutes `(null)` for null pointers unless null checks are disabled, computes string length, clamps by precision, writes left padding, string bytes, and right padding. The wide path converts `char32_t` input through a multibyte converter once to measure and again to write.

## Dependencies

Dependencies include optional wide-character support types and converters, string-length utilities, printf converter utilities, core structs, and the writer.

## Integration points

It is used for `%s`, pointer null rendering, and strerror rendering. Character conversion support elsewhere can share the same writer/padding conventions.

## Risks

Risks include multibyte conversion failures, precision measured in bytes after conversion, null-pointer policy differences, and output length mismatches for wide strings.

## Test/build signals

Build signals include printf builds with wide support enabled and disabled. Test signals include null strings, precision truncation, width, left justification, wide strings, invalid wide characters, and delegated pointer/strerror string cases.
