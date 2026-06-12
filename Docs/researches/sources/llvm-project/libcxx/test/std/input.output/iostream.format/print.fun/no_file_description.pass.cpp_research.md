# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/print.fun/no_file_description.pass.cpp

## Purpose

This source file is a libc++ conformance test for C++23 `<print>` function `no file description`. It lives in the iostream/input-output test tree and records the expected observable behavior for the standard-library facility named by its path and synopsis comments.

Relevant source synopsis:

- `fmemopen is available starting in Android M (API 23)`
- `<print>`
- `The FILE returned by fmemopen does not have file descriptor.`
- `This means the test could fail when the implementation uses a`
- `function that requires a file descriptor, for example write.`
- `This tests all print functions which takes a FILE* as argument.`
- `template<class... Args>`

## Important APIs/data structures

- Primary API/data structure under test: C++23 `<print>` function `no file description`.
- Local declarations and fixtures visible in the file include:
  - `static void test_print() {`
  - `static void test_println() {`
  - `static void test_println_blank_line() {`
  - `static void test_vprint_unicode() {`
  - `static void test_vprint_nonunicode() {`
  - `int main(int, char**) {`
- Validation surface includes approximately 17 assertion, test-macro, or compile-diagnostic marker occurrence(s) in this file.
- Included headers/test helpers shape the API surface: <array>, <cstdio>, <cassert>, <print>.

## Control flow

The file follows libc++ single-test structure: setup in `main`, target API invocation, and validation via 15 assertion or compile-time diagnostic signal(s).

## Dependencies

- Headers: <array>, <cstdio>, <cassert>, <print>.
- Lit metadata: REQUIRES: std-at-least-c++23; UNSUPPORTED: no-filesystem; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME; XFAIL: msvc; XFAIL: target={{.+}}-windows-gnu; XFAIL: availability-fp_to_chars-missing; XFAIL: target={{.+}}-android{{(eabi)?(21|22)}}.

## Integration points

Integrates with C++23 `<print>` tests and shared print-family helpers, covering stdout, `FILE*`, Unicode, non-Unicode, and shell-redirection variants.

## Risks

- lit metadata means results are configuration-sensitive and may be skipped or expected-failing on some platforms.
- format-string diagnostics, Unicode handling, and `to_chars` availability are implementation-sensitive.

## Test/build signals

- Expected signal is a clean libc++ `.pass.cpp` execution with no failed `assert` or test macro checks.
- Skips or expected failures are controlled by: REQUIRES: std-at-least-c++23; UNSUPPORTED: no-filesystem; UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME; XFAIL: msvc; XFAIL: target={{.+}}-windows-gnu; ... .
