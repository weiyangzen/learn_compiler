# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format.locale.pass.cpp

## Purpose
This test validates the standard locale overloads of `std::format` using compile-time checked `format-string` and `wformat-string` parameters. It runs the full shared format behavior suite through `std::format(std::locale(), fmt, args...)`.

## Important APIs and data structures
The file defines a `test` lambda accepting `test_format_string<CharT, Args...>`, calling `std::format(std::locale(), fmt, args...)`, and comparing the returned `std::basic_string<CharT>` to an expected view. `test_exception` is a no-op because after P2216 most invalid compile-time format strings are ill-formed and are covered by `.verify.cpp` tests.

## Control flow
`main` executes `format_tests<char, execution_modus::full>`, then optional narrow-character-to-wide-output coverage and `format_tests<wchar_t, execution_modus::full>`. Full mode enables heavy buffer boundary checks, type-specific matrices, floating-point cases, pointer tests, and buffer optimization tests from `format_tests.h`.

## Dependencies
The test includes `<format>`, `<iostream>`, and shared libc++ helpers including `format_tests.h`, `test_format_string.h`, `string_literal.h`, and diagnostic macros. It requires localization support and is gated for C++20-or-newer format availability.

## Integration points
This is the main positive-path locale driver for `std::format`. It shares the same generic test matrix as non-locale `format.pass.cpp`, letting the suite compare locale and non-locale overload behavior while separate tests focus on locale-specific `L` presentation.

## Risks
Since `test_exception` is intentionally empty, invalid format handling must be maintained in the corresponding verify file and runtime-format tests. The default `std::locale()` may hide locale-specific formatting regressions outside ordinary overload plumbing. Full mode also makes this file sensitive to broad changes in the shared header.

## Test/build signals
Lit marks it unsupported before C++20, unsupported without localization, and expected-failing when floating-point `to_chars` is absent. Passing means the full shared format suite produces exact expected strings via the locale overload for narrow and, when available, wide strings.
