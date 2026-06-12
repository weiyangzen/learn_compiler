# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.operations/atomics.types.operations.req/atomic_exchange_explicit.pass.cpp

## Purpose
This test verifies `std::atomic_exchange_explicit` free functions with an explicit memory order for volatile and non-volatile atomic objects.

## Important APIs/Data Structures
It uses `std::atomic<T>`, `std::atomic_exchange_explicit`, and `std::memory_order_seq_cst`. `TestEachAtomicType<TestFn>` provides broad atomic type instantiation.

## Control Flow
For each type, the non-volatile case exchanges `1` for `2` and checks that the old value is returned and the atomic stores `2`. The volatile case exchanges `3` for `4` with the same checks. Both calls are asserted to be `noexcept`.

## Dependencies
The file includes `<atomic>`, `<type_traits>`, `<cassert>`, `test_macros.h`, and `atomic_helpers.h`; it is `XFAIL` without 1024-bit atomics.

## Integration Points
It verifies the free-function explicit-memory-order surface and its interaction with the type coverage helper.

## Risks
The main risks are incorrect memory-order overload selection, absent volatile overloads, and old/new value mixups.

## Test/Build Signals
Passing requires compilation and successful runtime assertions for every helper-selected atomic type.
