# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/print.fun/print_tests.h

## Purpose

This source file is a libc++ conformance test for shared print-family test matrix for escaping, argument indexing, Unicode, NULs, and format errors. It lives in the iostream/input-output test tree and records the expected observable behavior for the standard-library facility named by its path and synopsis comments.

Relevant source synopsis:

- `*** Test escaping  ***`
- `*** Test argument ID ***`
- `*** Test many arguments ***`
- `*** Test embedded NUL character ***`
- `*** Test Unicode ***`
- `2-byte code points`
- `3-byte code points`

## Important APIs/data structures

- Primary API/data structure under test: shared print-family test matrix for escaping, argument indexing, Unicode, NULs, and format errors.
- Local declarations and fixtures visible in the file include:
  - `template <class TestFunction, class ExceptionTest>`
  - `void print_tests(TestFunction check, ExceptionTest check_exception) {`
  - `using namespace std::literals;`
- Validation surface includes approximately 3 assertion, test-macro, or compile-diagnostic marker occurrence(s) in this file.

## Control flow

The header calls supplied checker callbacks with successful output cases first, then invokes the exception checker for malformed format strings and invalid argument indexes. The callbacks are provided by individual print and vprint tests.

## Dependencies

- Only the C++ standard library components included by the source file and the libc++ test harness conventions visible in the file.

## Integration points

Integrates with C++23 `<print>` tests and shared print-family helpers, covering stdout, `FILE*`, Unicode, non-Unicode, and shell-redirection variants.

## Risks

- format-string diagnostics, Unicode handling, and `to_chars` availability are implementation-sensitive.

## Test/build signals

- Expected signal is a clean libc++ `.pass.cpp` execution with no failed `assert` or test macro checks.
