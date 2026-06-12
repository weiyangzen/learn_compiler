# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format_to.locale.verify.cpp

## Purpose
This negative compile test verifies compile-time rejection for invalid locale `std::format_to` calls. It mirrors the invalid-format coverage of the locale `format` verify test, but targets output-iterator overloads.

## Important APIs and data structures
The file declares external output pointers `char* out` and optionally `wchar_t* wout`, then calls `std::format_to(out, std::locale(), ...)` or the wide equivalent with malformed format strings. Diagnostics are specified with Clang verify comments using `expected-error-re` and `expected-note`.

## Control flow
All tests are in `void f()`. The narrow calls cover unmatched braces, missing arguments, invalid string options, locale-specific form misuse, dynamic width/precision numbering issues, and invalid type specifiers. The optional wide block repeats the same diagnostic expectations using `wout` and wide format string literals.

## Dependencies
The file includes `<format>`, `<locale>`, and `test_macros.h`. It is unsupported before C++20 and without localization, and carries the same floating-point `to_chars` expected-failure annotation as neighboring format tests.

## Integration points
This verify file complements `format_to.locale.pass.cpp`, whose exception callback intentionally does nothing for compile-time format strings. It validates consteval parsing and overload participation for the locale output-iterator API rather than string-returning `format`.

## Risks
Diagnostic matching depends on compiler and libc++ implementation wording. The declared output pointers are never defined because the file is intended for compile-time verification only; linking or running this file would be inappropriate. Runtime dynamic-format exceptions are outside this test's scope.

## Test/build signals
Passing requires every annotated invalid `format_to` expression to be diagnosed as expected. A successful compile of any malformed call indicates a regression in compile-time format-string checking for the locale output path.
