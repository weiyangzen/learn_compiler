# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.operations/atomics.types.operations.req/atomic_fetch_and_explicit.pass.cpp

## Purpose
This test validates `std::atomic_fetch_and_explicit` for integral atomics with explicit memory ordering.

## Important APIs/Data Structures
The central APIs are `std::atomic_fetch_and_explicit`, `std::memory_order_seq_cst`, and `std::atomic<T>`. `TestEachIntegralType` drives type coverage.

## Control Flow
For each integral type, both non-volatile and volatile atomics are initialized to `3`. The test applies bitwise AND with `2`, checks that the old value `3` is returned, verifies the new value `2`, and confirms the call is `noexcept`.

## Dependencies
It includes `<atomic>`, `<type_traits>`, `<cassert>`, `test_macros.h`, and `atomic_helpers.h`, with `XFAIL: !has-64-bit-atomics`.

## Integration Points
The file exercises libc++'s explicit-memory-order free-function bitwise AND overloads.

## Risks
Potential failures include bad overload participation, ignored memory-order argument, wrong bitwise result, or absent volatile overload.

## Test/Build Signals
The executable passes only when all assertions hold for every integral type.
