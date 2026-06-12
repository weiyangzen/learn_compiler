# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/output.streams/ostream.formatted/ostream.formatted.print/vprint_unicode.pass.cpp

## Purpose

This source file is a libc++ conformance test for `std::vprint_nonunicode`/`std::vprint_unicode` formatted output on `std::ostream`. It lives in the iostream/input-output test tree and records the expected observable behavior for the standard-library facility named by its path and synopsis comments.

Relevant source synopsis:

- `<ostream>`
- `void vprint_unicode(ostream& os, string_view fmt, format_args args);`
- `[ostream.formatted.print]/3`
- `If the function is vprint_unicode and os is a stream that refers to`
- `a terminal capable of displaying Unicode which is determined in an`
- `implementation-defined manner, writes out to the terminal using the`
- `native Unicode API;`

## Important APIs/data structures

- Primary API/data structure under test: `std::vprint_nonunicode`/`std::vprint_unicode` formatted output on `std::ostream`.
- Local declarations and fixtures visible in the file include:
  - `static void test_sentry_failure() {`
  - `struct sync_failure : public std::basic_streambuf<char> {`
  - `std::ostream os_tied(&buf_tied);`
  - `static void test_format_exception() {`
  - `static void test_write_failure() {`
  - `struct overflow_failure : public std::basic_streambuf<char> {`
  - `std::ostream os(&buf);`
  - `static void test_stream_formatting() {`
- Validation surface includes approximately 25 assertion, test-macro, or compile-diagnostic marker occurrence(s) in this file.
- Included headers/test helpers shape the API surface: <cassert>, <ostream>, <sstream>, "assert_macros.h", "concat_macros.h", "print_tests.h", "test_format_string.h", "test_macros.h".

## Control flow

The test builds local checker lambdas or helper functions, formats into a stream or `FILE*`, compares captured bytes with expected strings, and separately exercises sentry, formatting, write-failure, and exception paths where present.

## Dependencies

- Headers: <cassert>, <ostream>, <sstream>, "assert_macros.h", "concat_macros.h", "print_tests.h", "test_format_string.h", "test_macros.h".
- Lit metadata: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20; UNSUPPORTED: libcpp-has-no-unicode; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME; TODO PRINT Investigate see https://reviews.llvm.org/D156585; UNSUPPORTED: no-filesystem; XFAIL: availability-fp_to_chars-missing.

## Integration points

Integrates with libc++ `std/input.output/iostream.format/output.streams` coverage for ostream formatted, unformatted, sentry, seek, and standard object behavior.

## Risks

- lit metadata means results are configuration-sensitive and may be skipped or expected-failing on some platforms.
- format-string diagnostics, Unicode handling, and `to_chars` availability are implementation-sensitive.
- custom stream buffer failure paths must preserve correct iostate and exception ordering.

## Test/build signals

- Expected signal is a clean libc++ `.pass.cpp` execution with no failed `assert` or test macro checks.
- Skips or expected failures are controlled by: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20; UNSUPPORTED: libcpp-has-no-unicode; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME; TODO PRINT Investigate see https://reviews.llvm.org/D156585; UNSUPPORTED: no-filesystem; ... .
