# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/formatted_size.locale.pass.cpp

## Purpose
This runtime test validates locale-taking `std::formatted_size` overloads for ordinary and wide format strings. It checks that the computed size equals the expected formatted output length.

## Important APIs/Data Structures
The central API is `std::formatted_size(std::locale(), fmt, args...)`. The test uses `test_format_string` to keep format strings in the checked compile-time path and `std::basic_string_view` for expected output.

## Control Flow
A templated `test` lambda computes the formatted size with a default-constructed locale and asserts equality with `expected.size()`. `main` drives the lambda through `format_tests` in partial mode for `char`, char-to-wide conversions, and optional `wchar_t`.

## Dependencies
The file includes `<format>`, `<locale>`, assertions, and shared helper headers `format_tests.h`, `string_literal.h`, and `test_format_string.h`. It requires localization support.

## Integration Points
This test connects the common format test corpus to the locale overloads of `formatted_size`. It complements actual output tests by checking the size-only API on the same expected values.

## Risks
It does not directly verify locale-specific grouping or decimal-point effects; the locale object is default constructed and most coverage is inherited from common helper cases. The exception lambda is intentionally empty because P2216 turns many runtime errors into compile errors.

## Test/Build Signals
The test is C++20-only, unsupported without localization, disabled for a GCC always-inline issue, and `XFAIL`s when floating-point `to_chars` is unavailable. Runtime failure appears as an assertion failure.
