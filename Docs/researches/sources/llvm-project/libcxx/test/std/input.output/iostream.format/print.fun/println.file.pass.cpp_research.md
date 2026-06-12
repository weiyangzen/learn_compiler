# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/print.fun/println.file.pass.cpp

## Purpose

This source file is a libc++ conformance test for C++23 `<print>` function `println FILE*`. It lives in the iostream/input-output test tree and records the expected observable behavior for the standard-library facility named by its path and synopsis comments.

Relevant source synopsis:

- `The error exception has no system error string.`
- `<print>`
- `template<class... Args>`
- `void println(FILE* stream, format_string<Args...> fmt, Args&&... args);`
- `In the library when the stdout is redirected to a file it is no`
- `longer considered a terminal and the special terminal handling is no`
- `longer executed. There are tests in`

## Important APIs/data structures

- Primary API/data structure under test: C++23 `<print>` function `println FILE*`.
- Local declarations and fixtures visible in the file include:
  - `std::string out(std::istreambuf_iterator<char>{stream}, {});`
  - `static void test_wide_stream() {`
  - `static void test_read_only() {`
  - `static void test_new_line() {`
  - `static void test_println_blank_line() {`
  - `int main(int, char**) {`
- Validation surface includes approximately 29 assertion, test-macro, or compile-diagnostic marker occurrence(s) in this file.
- Included headers/test helpers shape the API surface: <algorithm>, <array>, <cassert>, <cstddef>, <cstdio>, <fstream>, <fstream>, <iterator>, <print>, <string_view>.

## Control flow

The test builds local checker lambdas or helper functions, formats into a stream or `FILE*`, compares captured bytes with expected strings, and separately exercises sentry, formatting, write-failure, and exception paths where present.

## Dependencies

- Headers: <algorithm>, <array>, <cassert>, <cstddef>, <cstdio>, <fstream>, <fstream>, <iterator>, <print>, <string_view>, "assert_macros.h", "concat_macros.h", ... .
- Lit metadata: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20; UNSUPPORTED: no-filesystem; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME; XFAIL: availability-fp_to_chars-missing; XFAIL: LIBCXX-ANDROID-FIXME.

## Integration points

Integrates with C++23 `<print>` tests and shared print-family helpers, covering stdout, `FILE*`, Unicode, non-Unicode, and shell-redirection variants.

## Risks

- lit metadata means results are configuration-sensitive and may be skipped or expected-failing on some platforms.
- format-string diagnostics, Unicode handling, and `to_chars` availability are implementation-sensitive.
- custom stream buffer failure paths must preserve correct iostate and exception ordering.

## Test/build signals

- Expected signal is a clean libc++ `.pass.cpp` execution with no failed `assert` or test macro checks.
- Skips or expected failures are controlled by: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20; UNSUPPORTED: no-filesystem; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME; XFAIL: availability-fp_to_chars-missing; XFAIL: LIBCXX-ANDROID-FIXME.
- Wide-character assertions are conditional on wide-character availability.
