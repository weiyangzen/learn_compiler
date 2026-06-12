# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format_to_n.locale.verify.cpp

## Purpose
This verify test checks that the locale-taking overloads of `std::format_to_n` reject malformed compile-time format strings after P2216. It covers both `char` and, when available, `wchar_t` format strings.

## Important APIs/Data Structures
The file targets `std::format_to_n(out, n, std::locale(), fmt, args...)` and its wide-character equivalent. The declared `extern char* out` and optional `extern wchar_t* wout` are only sinks for overload resolution; they are not runtime objects in this negative compile test.

## Control Flow
`void f()` contains a sequence of intentionally ill-formed calls. Each call is annotated with `expected-error-re` and an expected note mentioning `__throw_format_error`, proving the consteval `basic_format_string` parser rejects bad syntax or argument/specifier mismatches.

## Dependencies
The test includes `<format>` and `<locale>`, plus `test_macros.h` for feature macros such as `TEST_HAS_NO_WIDE_CHARACTERS`. It depends on the libc++ verify-test harness interpreting `expected-error` comments.

## Integration Points
This file integrates with the locale overload set of C++20 formatting functions and the libc++ test runner's compile-fail mode. It complements runtime locale formatting tests by checking that invalid literal format strings fail before runtime.

## Risks
The diagnostics match broad regexes but still rely on implementation details such as the internal throw helper name. It is also marked `XFAIL` for platforms missing floating-point `to_chars`, so unrelated availability can mask coverage.

## Test/Build Signals
The file is unsupported before C++20 and without localization. Success means compilation fails exactly where expected; successful compilation would be a regression.
