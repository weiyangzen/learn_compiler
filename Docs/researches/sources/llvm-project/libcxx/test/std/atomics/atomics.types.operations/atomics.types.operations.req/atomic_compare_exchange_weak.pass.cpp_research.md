# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.operations/atomics.types.operations.req/atomic_compare_exchange_weak.pass.cpp

## Purpose
This test validates the non-explicit `std::atomic_compare_exchange_weak` free functions for non-volatile and volatile atomics.

## Important APIs/Data Structures
The tested API is `std::atomic_compare_exchange_weak`. `c_cmpxchg_weak_loop` from `cmpxchg_loop.h` handles spurious weak compare-exchange failure during the success path. `TestEachAtomicType` supplies the type matrix.

## Control Flow
For each type, a helper loop performs a weak compare-exchange from `1` to `2` until success is observed. Then a direct weak compare-exchange is attempted with stale expected value `1`; it must fail, leave the atomic at `2`, and update expected to `2`. The test repeats this with a volatile atomic object.

## Dependencies
The file includes `<atomic>`, `<type_traits>`, `<cassert>`, `<cmpxchg_loop.h>`, `test_macros.h`, and `atomic_helpers.h`. It is `XFAIL` without 1024-bit atomic support.

## Integration Points
It connects the C-style atomic API to libc++'s helper loop for weak operations, ensuring the free functions expose the same semantics as member operations.

## Risks
Weak compare-exchange can fail spuriously, so the success phase must use the helper loop. Other risks are incorrect expected-value update and missing volatile overloads.

## Test/Build Signals
The test passes when all assertions and `ASSERT_NOEXCEPT` checks hold across the atomic type set.
