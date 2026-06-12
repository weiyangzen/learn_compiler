# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/print.fun/vprint_unicode.sh.cpp

## Purpose

This source file is a libc++ conformance test for C++23 `<print>` function `vprint unicode`. It lives in the iostream/input-output test tree and records the expected observable behavior for the standard-library facility named by its path and synopsis comments.

Relevant source synopsis:

- `<print>`
- `void vprint_unicode(string_view fmt, format_args args);`
- `Testing this properly is quite hard; the function unconditionally`
- `writes to stdout. When stdout is redirected to a file it is no longer`
- `considered a terminal. The function is a small wrapper around`
- `void vprint_unicode(FILE* stream, string_view fmt, format_args args);`
- `So do minimal tests for this function and rely on the FILE* overload`

## Important APIs/data structures

- Primary API/data structure under test: C++23 `<print>` function `vprint unicode`.
- Local declarations and fixtures visible in the file include:
  - `int main(int, char**) {`
- Validation surface includes approximately 0 assertion, test-macro, or compile-diagnostic marker occurrence(s) in this file.
- Included headers/test helpers shape the API surface: <print>.

## Control flow

The test builds local checker lambdas or helper functions, formats into a stream or `FILE*`, compares captured bytes with expected strings, and separately exercises sentry, formatting, write-failure, and exception paths where present.

## Dependencies

- Headers: <print>.
- Lit metadata: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20; UNSUPPORTED: no-filesystem; UNSUPPORTED: libcpp-has-no-unicode; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME; XFAIL: availability-fp_to_chars-missing; RUN: %{build}; RUN: echo -n "1234 一二三四 true 0x0" > %t.expected; RUN: %{exec} %t.exe > %t.actual; ... .

## Integration points

Integrates with C++23 `<print>` tests and shared print-family helpers, covering stdout, `FILE*`, Unicode, non-Unicode, and shell-redirection variants.

## Risks

- lit metadata means results are configuration-sensitive and may be skipped or expected-failing on some platforms.
- format-string diagnostics, Unicode handling, and `to_chars` availability are implementation-sensitive.
- byte-for-byte output comparisons are sensitive to newline, buffering, and platform stream translation.

## Test/build signals

- Expected signal is successful build/run under lit plus exact comparison of redirected output when `diff` is present.
- Skips or expected failures are controlled by: UNSUPPORTED: c++03, c++11, c++14, c++17, c++20; UNSUPPORTED: no-filesystem; UNSUPPORTED: libcpp-has-no-unicode; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME; XFAIL: availability-fp_to_chars-missing; ... .
