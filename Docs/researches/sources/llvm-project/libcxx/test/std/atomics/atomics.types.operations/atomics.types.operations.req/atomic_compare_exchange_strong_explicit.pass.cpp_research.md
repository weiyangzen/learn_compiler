# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.operations/atomics.types.operations.req/atomic_compare_exchange_strong_explicit.pass.cpp

## Purpose
This test covers `std::atomic_compare_exchange_strong_explicit`, including success/failure memory-order parameters and volatile overloads.

## Important APIs/Data Structures
The APIs under test are `std::atomic<T>`, `std::atomic_compare_exchange_strong_explicit`, and `std::memory_order_seq_cst`. `TestFn<T>` runs the assertions across all atomic test types via `TestEachAtomicType`.

## Control Flow
For each type, the test starts with expected value `1` and atomic value `1`, performs a successful exchange to `2`, then performs a failing exchange to `3` using the now-stale expected object. It checks the returned boolean, the stored atomic value, and the updated expected value. The same sequence runs against `volatile atomic<T>`.

## Dependencies
It includes `<atomic>`, `<type_traits>`, `<cassert>`, `test_macros.h`, and `atomic_helpers.h`. The test is expected to fail on configurations without 1024-bit atomics.

## Integration Points
The file validates libc++'s free-function compare-exchange bridge with explicit memory ordering, not just member functions.

## Risks
Incorrect order-parameter forwarding, missing volatile overloads, or failure to update `expected` on compare failure are the primary risks.

## Test/Build Signals
Runtime assertions and `ASSERT_NOEXCEPT` are the success signals.
