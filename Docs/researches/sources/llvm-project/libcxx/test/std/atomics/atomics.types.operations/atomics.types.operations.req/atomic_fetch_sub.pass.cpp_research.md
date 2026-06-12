# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.operations/atomics.types.operations.req/atomic_fetch_sub.pass.cpp

## Purpose
This test validates non-explicit `std::atomic_fetch_sub` for integral and pointer atomic types.

## Important APIs/Data Structures
The main APIs are `std::atomic_fetch_sub`, `std::atomic<T>`, and atomic `difference_type`. `TestEachIntegralType` covers integral atomics; `testp<int*>` and `testp<const int*>` cover pointer decrementing.

## Control Flow
Integral cases initialize to `3`, subtract `2`, assert old value `3`, and verify stored value `1`. Pointer cases initialize to `&a[2]`, subtract `2`, and verify the atomic pointer reaches `&a[0]`. Both volatile and non-volatile versions are tested.

## Dependencies
The file includes `<atomic>`, `<type_traits>`, `<cassert>`, `test_macros.h`, and `atomic_helpers.h`, and is `XFAIL: !has-64-bit-atomics`.

## Integration Points
It exercises both arithmetic and pointer free-function subtraction semantics in the required atomics API.

## Risks
Risks include element-size pointer arithmetic mistakes, old/new return confusion, and missing volatile overloads.

## Test/Build Signals
The test passes through runtime assertions and `ASSERT_NOEXCEPT` checks.
