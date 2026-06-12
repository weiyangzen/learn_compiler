# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/unicode.pass.cpp

## Purpose
This runtime test validates Unicode display-width handling in standard format specifiers. It checks padding and precision truncation for single code points, extended grapheme clusters, and libc++ behavior for malformed UTF sequences.

## Important APIs/Data Structures
The main API is `std::format` through a templated `check` helper that compares output with an expected `basic_string_view`. `MAKE_STRING_VIEW` adapts UTF literals to `char` and optional `wchar_t`. Test groups cover one-column and two-column code points, P1868 examples, and malformed byte sequences guarded by `_LIBCPP_VERSION`.

## Control Flow
`test_single_code_point_fill` checks centering based on estimated display width. `test_single_code_point_truncate` checks precision truncation without splitting wide code points. `test_P1868` exercises representative grapheme clusters, including combining marks and ZWJ emoji sequences. `test_malformed_code_point` covers libc++-specific malformed UTF-8 handling for `char`.

## Dependencies
The file includes `<format>`, assertions, and helpers `make_string.h`, `string_literal.h`, and `test_format_string.h`. It requires Unicode support and is disabled on platforms marked `libcpp-has-no-unicode`.

## Integration Points
The test protects the implementation of Unicode width estimation used by string formatting alignment and precision. It complements more focused extended-grapheme boundary tests elsewhere by checking public `std::format` behavior.

## Risks
Unicode width rules and implementation-specific malformed-sequence behavior are subtle. The malformed UTF coverage is only active for libc++ and has a TODO gap for 16-bit `CharT`.

## Test/Build Signals
The file is C++20-only, disabled for a GCC always-inline issue, unsupported without Unicode, and `XFAIL`ed when floating-point `to_chars` is unavailable. Runtime assertion failures identify width or truncation regressions.
