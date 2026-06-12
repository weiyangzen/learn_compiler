# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.three.way/lexicographical_compare_three_way.pass.cpp

## Purpose
This C++20 test validates the default-comparator overload of `std::lexicographical_compare_three_way`. It checks iterator-category combinations, comparison category propagation, unordered partial ordering, proxy iterators, and constexpr execution.

## Important APIs/data structures
Important APIs are `std::lexicographical_compare_three_way(first1, last1, first2, last2)` and comparison category types from `<compare>`. Helpers include `test_lexicographical_compare`, `test_given_iterator_types`, `test_iterator_types`, `test_comparison_categories`, and `test_proxy_iterators`.

## Control flow
The iterator matrix compares empty, prefix, equal, less, and greater array pairs for all combinations of raw, const raw, input, forward, bidirectional, random-access, and contiguous iterators. Category tests use `StrongOrder`, `WeakOrder`, and `PartialOrder` test comparison types, including an unordered partial-order case. A `std::vector<bool>` case verifies proxy references.

## Dependencies
Depends on `<array>`, `<algorithm>`, `<cassert>`, `<compare>`, `<concepts>`, `<vector>`, plus `test_macros.h`, `test_comparisons.h`, and `test_iterators.h`. It is disabled before C++20.

## Integration points
This file guards libc++'s three-way lexicographical algorithm and its optimized random-access path while ensuring input-iterator correctness remains intact.

## Risks
Risks include returning the wrong comparison category, mishandling length-only differences, incorrect fast-path distance arithmetic, or failure with proxy references. The test does not use a custom comparator; that is covered separately.

## Test/build signals
Pass signals are runtime assertions and `static_assert(test())`.
