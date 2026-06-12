# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/partial.sort.copy/partial_sort_copy.pass.cpp

## Purpose
This classic algorithm test verifies `std::partial_sort_copy` without a custom comparator. It checks that the output contains the smallest values in sorted order, that the returned output iterator is correct, and that no-op empty ranges leave inputs unchanged.

## Important APIs/data structures
The primary API is `std::partial_sort_copy(first, last, result_first, result_last)`. The templated `test<T, Iter, OutIter>` covers raw and `random_access_iterator` wrappers, including `MoveOnly` output value types in C++11 and later.

## Control flow
`main` first checks a no-op call with equal input and output bounds. The test template loops over all input lengths `n` and output capacities `m` below 15, checks the returned iterator, sortedness of the output prefix, permutation preservation when output can hold all input, and a boundary-count property for truncated output. A fixed five-element case verifies the first three ascending results exactly.

## Dependencies
Depends on `<algorithm>`, `<cassert>`, `test_macros.h`, `test_iterators.h`, and `MoveOnly.h`. C++20 modes additionally exercise constexpr evaluation through `static_assert`.

## Integration points
This test is part of libc++'s legacy `<algorithm>` conformance suite for partial sorting. It guards interactions between input iterators, random-access destination iterators, move-only values, and the algorithm's returned iterator contract.

## Risks
A broken heap selection step can still produce sorted output but choose the wrong subset; the boundary-count check is designed to catch that. Because the input pattern is fixed, it may not expose all duplicate or pathological ordering bugs.

## Test/build signals
Runtime success is all assertions passing for every iterator/value instantiation. In C++20 and newer, the same template is required to pass under `static_assert`, proving constexpr availability.
