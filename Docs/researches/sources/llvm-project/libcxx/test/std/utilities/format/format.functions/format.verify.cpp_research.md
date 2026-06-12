# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/format.verify.cpp

## Purpose
This negative compile test validates that invalid non-locale `std::format` calls are rejected at compile time. It also includes a P2418-related bit-field case to ensure forwarding-reference argument handling rejects binding a non-const reference to a bit-field.

## Important APIs and data structures
The file consists of intentionally ill-formed `std::format(...)` expressions annotated with `expected-error-re`, `expected-note`, or `expected-error`. It defines a small `struct tiny { int bit : 1; };` for the P2418 bit-field diagnostic. `TEST_IGNORE_NODISCARD` suppresses nodiscard noise around calls whose only purpose is diagnosis.

## Control flow
Function `f()` lists malformed narrow format strings and invalid argument/specifier combinations, then repeats them for wide format strings when available. Function `P2418()` constructs `tiny` and formats `t.bit`, expecting a non-const reference binding error for both narrow and optional wide paths.

## Dependencies
The file includes `<format>` and `test_macros.h`. It is unsupported before C++20 and expected-failing when floating-point `to_chars` is unavailable. It relies on the compiler's verify test mode to match diagnostics rather than runtime execution.

## Integration points
This file complements `format.pass.cpp`, whose exception callback is empty for compile-time format strings. It exercises the consteval parser for `basic_format_string`, argument availability checks, invalid type option checks, and argument forwarding semantics for bit-fields.

## Risks
The expected diagnostics include compiler phrasing for consteval failures and bit-field reference binding, which may vary between compiler versions. Since this is a compile-only test, it does not validate runtime `std::format_error` behavior for dynamic format strings.

## Test/build signals
Passing requires every annotated invalid call to emit the expected diagnostic and no unexpected diagnostics elsewhere. If the parser accidentally accepts malformed compile-time strings, the corresponding `expected-error` is not satisfied and the verify run fails.
