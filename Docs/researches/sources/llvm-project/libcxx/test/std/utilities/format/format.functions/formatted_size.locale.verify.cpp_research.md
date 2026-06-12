# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/formatted_size.locale.verify.cpp

## Purpose
This compile-fail test confirms locale-taking `std::formatted_size` overloads reject invalid checked format strings. It covers `char` and optional wide-character format strings.

## Important APIs/Data Structures
The target API is `std::formatted_size(std::locale(), fmt, args...)`. `TEST_IGNORE_NODISCARD` suppresses nodiscard warnings so diagnostic checks focus on format-string validity.

## Control Flow
`void f()` invokes `std::formatted_size` with malformed braces, missing arguments, invalid flags for strings, bad nested replacement fields, and incompatible presentation types. Each call is annotated with expected consteval errors and notes.

## Dependencies
The file includes `<format>`, `<locale>`, and `test_macros.h`. It depends on libc++'s verify infrastructure and on compile-time checking for `format-string` and `wformat-string`.

## Integration Points
The test protects the locale overload entry point for size computation and aligns it with the compile-time validation behavior tested for `format`, `format_to`, and `format_to_n`.

## Risks
Diagnostic expectations mention internal implementation details, so parser refactors can cause test churn. It is also unavailable on no-localization configurations.

## Test/Build Signals
This is a C++20 verify test, unsupported without localization and `XFAIL`ed for missing floating-point `to_chars`. Passing means compilation emits all expected diagnostics.
