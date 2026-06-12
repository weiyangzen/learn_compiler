# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format.dynamic_format.pass.cpp

## Purpose
This C++26-oriented test checks that `std::dynamic_format` can feed runtime format strings into the non-locale `std::format` overloads. It validates that `dynamic-format-string<CharT>` is accepted by `basic_format_string` and that runtime parsing/error behavior matches the shared format test suite.

## Important APIs and data structures
The file defines a generic `test` lambda that calls `std::format(std::dynamic_format(fmt), args...)` and compares the result. A companion `test_exception` lambda verifies `std::format_error` and exact `what()` text for runtime-invalid format strings. The test delegates coverage to `format_tests<CharT, execution_modus::partial>` and `format_tests_char_to_wchar_t` from `format_tests.h`.

## Control flow
`main` invokes the shared format tests for `char`, then optionally checks formatting of narrow `char` values into wide output and runs the shared partial suite for `wchar_t`. The shared suite supplies valid formatting and invalid format-string cases; this driver changes only the top-level API under test by wrapping the format string in `std::dynamic_format`.

## Dependencies
The file includes `<format>`, `<cassert>`, `<vector>`, and test headers `test_macros.h`, `format_tests.h`, `string_literal.h`, `assert_macros.h`, and `concat_macros.h`. It is gated to C++26-style availability by `UNSUPPORTED: c++03` through `c++23`.

## Integration points
This is a top-level integration test for `std::dynamic_format`, `basic_format_string` construction from a dynamic format string, and `std::format` runtime checking. It intentionally relies on `format_tests.h` for breadth and on separate format string constructor tests for the lower-level dynamic-format-string basics.

## Risks
Because this driver uses the partial shared suite, it does not cover the heavy full matrix of every format type and buffer boundary case. Its exception checks are runtime checks; compile-time invalid format rejection is covered by other `.verify.cpp` tests. It is also sensitive to exact libc++ diagnostic messages.

## Test/build signals
The test is unsupported before C++26 and expected-failing when floating-point `to_chars` is unavailable. Passing indicates that runtime dynamic format strings produce the same outputs and runtime exceptions as the ordinary format path for the partial shared suite.
