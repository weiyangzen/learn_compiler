# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/sort/sort_constexpr_comp.pass.cpp

## Purpose
This test verifies constexpr-capable `std::sort` with an explicit comparator. It checks descending value sorting and pointer sorting with `std::greater<T*>` across raw, wrapped, and contiguous iterators.

## Important APIs/data structures
Important APIs are `std::sort(first, last, std::greater<T>())` and `std::sort(first, last, std::greater<T*>())`. Helpers `test<N, T, Iter>` and `test_pointers<N, T, Iter>` assert comparator-sortedness and permutation preservation.

## Control flow
`main` executes small and `LargeN` value tests for raw and random-access iterators, then move-only variants in C++11 and later. Pointer-array cases cover character, const character, and integer pointees. C++20 adds contiguous iterators and `static_assert` coverage for all value and pointer combinations.

## Dependencies
Depends on `<algorithm>`, `<cassert>`, `<functional>`, `test_macros.h`, `test_iterators.h`, and `MoveOnly.h`. Compile-time checks are gated by `TEST_STD_VER >= 20`.

## Integration points
It complements `sort_constexpr.pass.cpp` by proving comparator forwarding remains constexpr-friendly and works for pointer ordering.

## Risks
Risks include accidental use of default ordering in comparator overloads, comparator type not being usable in constant evaluation, or pointer-comparison path differences. The data generator is deterministic and not intended as a runtime stress test.

## Test/build signals
Runtime assertions plus C++20 `static_assert` instantiations are the test signals.
