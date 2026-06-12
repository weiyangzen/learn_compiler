# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.operations/atomics.types.operations.req/atomic_exchange.pass.cpp

## Purpose
This test validates the non-explicit `std::atomic_exchange` free functions for `std::atomic<T>*` and `volatile std::atomic<T>*`.

## Important APIs/Data Structures
The APIs are `std::atomic<T>` and `std::atomic_exchange`. `TestFn<T>` applies the test to every type supplied by `TestEachAtomicType`.

## Control Flow
For each type, the test initializes a non-volatile atomic to `1`, exchanges in `2`, and asserts that the returned old value is `1` and the new stored value is `2`. It repeats the same pattern for a volatile atomic initialized to `3` and exchanged to `4`.

## Dependencies
Includes are `<atomic>`, `<type_traits>`, `<cassert>`, `test_macros.h`, and `atomic_helpers.h`. The file is `XFAIL` on targets without 1024-bit atomics.

## Integration Points
The test checks libc++'s free-function exchange API across the generic atomic type matrix, including volatile overload availability.

## Risks
Regression risks include returning the new value instead of the old value, missing volatile support, or losing `noexcept`.

## Test/Build Signals
Runtime `assert` checks and `ASSERT_NOEXCEPT` provide the pass/fail signal.
