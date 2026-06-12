# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.bad/what.pass.cpp

## Purpose

This test verifies `std::bad_expected_access<E>::what()` for typed error payloads.

## Important APIs/Data Structures

The tested API is `const char* what() const noexcept override`. It instantiates `std::bad_expected_access<int>` and `std::bad_expected_access<Foo>`.

## Control Flow

`main` constructs const exceptions for both error types, calls `what()`, asserts the returned pointer is not null, and verifies the call is `noexcept`.

## Dependencies

It includes `<expected>`, `<cassert>`, `<utility>`, and `test_macros.h`. The file is unsupported before C++23.

## Integration Points

This complements the void-specialization `what()` test and typed payload access tests. It ensures exception diagnostics exist regardless of error payload type.

## Risks

Returning null or throwing from `what()` violates normal exception expectations and can break generic logging/error code. The exact text is intentionally not asserted, so only availability and safety are covered.

## Test/Build Signals

Runtime assertions and `ASSERT_NOEXCEPT` are the signal. The test should compile and run for both primitive and user-defined error payloads.
