# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.functions/formatted_size.verify.cpp

## Purpose
This verify test checks that non-locale `std::formatted_size` performs compile-time rejection of invalid format strings. It mirrors the locale verify file without passing a `std::locale`.

## Important APIs/Data Structures
The target overloads are `std::formatted_size(fmt, args...)` and wide equivalents. `TEST_IGNORE_NODISCARD` is used around calls because the function result is intentionally unused.

## Control Flow
The body of `f()` enumerates invalid format expressions and uses `expected-error-re` plus expected notes to assert compile-time parser failures. Wide-character cases are conditionally included.

## Dependencies
The test includes `<format>` and `test_macros.h`. It depends on consteval format-string validation and the libc++ verify harness.

## Integration Points
This test verifies that `formatted_size` participates in the same P2216 checked-format-string contract as other formatting functions.

## Risks
The expected diagnostics include implementation-specific notes, making the file sensitive to diagnostic wording changes. Since it is a negative test, it does not validate successful size computation paths.

## Test/Build Signals
The file is unsupported before C++20 and `XFAIL`ed when floating-point `to_chars` is unavailable. Passing requires all annotated invalid calls to fail compilation.
