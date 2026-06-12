# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.operations/atomics.types.operations.req/atomic_fetch_sub_explicit.pass.cpp

## Purpose
This test verifies `std::atomic_fetch_sub_explicit` for integral and pointer atomic types with memory-order arguments.

## Important APIs/Data Structures
It uses `std::atomic_fetch_sub_explicit`, `std::memory_order_seq_cst`, `std::memory_order_relaxed`, `std::atomic<T>`, `TestEachIntegralType`, and the pointer helper `testp<T>`.

## Control Flow
Integral cases subtract `2` from `3`, expecting return value `3` and stored value `1`. Pointer cases move from `&a[2]` to `&a[0]`. The same assertions are performed for volatile atomics, and `noexcept` is checked with relaxed ordering.

## Dependencies
Includes are `<atomic>`, `<type_traits>`, `<cassert>`, `test_macros.h`, and `atomic_helpers.h`. The file is `XFAIL` without 64-bit atomics.

## Integration Points
It checks the explicit-memory-order free-function fetch-sub overloads for scalar and pointer atomic forms.

## Risks
Potential regressions include incorrect pointer scaling, bad order-parameter overload resolution, and volatile omission.

## Test/Build Signals
All assertions and `ASSERT_NOEXCEPT` checks must pass.
