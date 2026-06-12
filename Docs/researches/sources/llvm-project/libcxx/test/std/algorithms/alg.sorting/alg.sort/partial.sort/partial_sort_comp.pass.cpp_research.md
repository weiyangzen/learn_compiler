# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/partial.sort/partial_sort_comp.pass.cpp

## Purpose
This test verifies `std::partial_sort` with a custom comparator. It uses `std::greater<T>` to ensure the sorted prefix contains the largest elements in descending order.

## Important APIs/data structures
The important API is `std::partial_sort(first, middle, last, std::greater<T>())`. The templated `test<T, Iter>` is instantiated for raw pointers, libc++ random-access iterators, and move-only values when supported.

## Control flow
`main` checks a comparator no-op on an empty range. The template runs every `(n, m)` prefix combination on a fixed 15-element input, asserts descending sortedness of the prefix, verifies the whole active range remains a permutation, checks that no tail element is greater than the last prefix element, then restores the input. A fixed five-element case expects `5, 4, 3` first.

## Dependencies
Depends on `<algorithm>`, `<cassert>`, `<functional>`, `test_macros.h`, `test_iterators.h`, and `MoveOnly.h`. C++20 constexpr assertions mirror runtime coverage.

## Integration points
This complements the ascending partial sort test and catches comparator forwarding mistakes in libc++'s heap-based partial sorting path.

## Risks
Wrong comparator polarity, accidental `operator<` use, or incorrect handling of move-only swaps are the principal risks. The deterministic input is useful but not exhaustive over all duplicate arrangements.

## Test/build signals
Runtime assertions and C++20 `static_assert` instantiations are the pass signals.
