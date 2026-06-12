# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.operations/atomics.types.operations.req/atomic_fetch_and.pass.cpp

## Purpose
This test verifies non-explicit `std::atomic_fetch_and` for integral atomic types, including volatile overloads.

## Important APIs/Data Structures
The relevant APIs are `std::atomic<T>` and `std::atomic_fetch_and`. `TestFn<T>` is applied through `TestEachIntegralType`.

## Control Flow
For each integral type, a non-volatile atomic starts at `3`; bitwise AND with `2` should return old value `3` and store `2`. A volatile atomic follows the same sequence. The operation is also checked for `noexcept`.

## Dependencies
The file includes `<atomic>`, `<type_traits>`, `<cassert>`, `test_macros.h`, and `atomic_helpers.h`. It is marked `XFAIL: !has-64-bit-atomics`.

## Integration Points
It covers the C-style free-function bitwise atomic operation for the integral type matrix.

## Risks
Incorrect old-value return, wrong bitwise result, or missing volatile overloads would break conformance.

## Test/Build Signals
Runtime assertions and `ASSERT_NOEXCEPT` provide the signal.
