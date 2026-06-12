# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/partial.sort/partial_sort.pass.cpp

## Purpose
This classic test verifies `std::partial_sort` without an explicit comparator. It checks that the prefix `[first, middle)` is sorted and contains the smallest elements while the full operated range remains a permutation of the original.

## Important APIs/data structures
The central API is `std::partial_sort(first, middle, last)`. The templated `test<T, Iter>` covers raw pointers and `random_access_iterator`, with `MoveOnly` values enabled for C++11 and later.

## Control flow
`main` starts with a no-op call on a single integer. The template iterates every prefix length `m` for every range length `n` up to fourteen, calls `partial_sort`, asserts prefix sortedness, verifies permutation over `[first, last)`, checks that no unsorted element is less than the final sorted prefix element, and resets the work buffer. A fixed five-element case expects the first three elements to be `1, 2, 3`.

## Dependencies
Depends on `<algorithm>`, `<cassert>`, and libc++ `test_macros.h`, `test_iterators.h`, and `MoveOnly.h`. C++20 modes require the same tests to be constexpr-valid.

## Integration points
This file guards libc++'s legacy partial-sort implementation for ordinary ascending ordering and move-only sortable values. It is a local correctness test for heap selection and final prefix sort behavior.

## Risks
The main risk is an implementation that sorts the prefix but chooses the wrong elements; the unsorted-tail comparison and permutation checks catch that. The fixed 15-element pattern does not cover every adversarial input.

## Test/build signals
Signals are runtime assertions in all modes and C++20 `static_assert` checks for each supported iterator/value instantiation.
