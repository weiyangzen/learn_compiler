# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/partial.sort/ranges_partial_sort.pass.cpp

## Purpose
This C++20 ranges test validates `std::ranges::partial_sort` for iterator/sentinel and range overloads. It checks constraints, return iterator, prefix correctness, custom comparator support, and projection support.

## Important APIs/data structures
Key APIs are `std::ranges::partial_sort(first, middle, last, comp, proj)` and `std::ranges::partial_sort(range, middle, comp, proj)`. The file defines `HasPartialSortIt`, `HasPartialSortR`, and helper templates that exercise random-access and contiguous iterators with both common and non-common sentinels.

## Control flow
The test begins with SFINAE `static_assert`s rejecting bad random-access iterators, bad sentinels, non-copyable comparators, and const iterators that are not sortable. `test_one` compares the prefix against a fully sorted reference and checks the returned iterator equals the end. A matrix of sequence shapes and every middle position is tested, followed by blocks for `std::ranges::greater` and member projection.

## Dependencies
Depends on standard ranges/concepts/algorithm headers plus `almost_satisfies_types.h` and `test_iterators.h`. It is disabled before C++20.

## Integration points
It integrates with libc++'s ranges sorting suite and verifies the shared `sortable` constraint machinery also used by `ranges::sort`, `ranges::stable_sort`, and heap algorithms.

## Risks
Potential failures include overaccepting unsortable const iterators, returning the sentinel rather than iterator, corrupting the tail, or ignoring projections. The assertions check the sorted prefix but not stability, which `partial_sort` does not guarantee.

## Test/build signals
Pass requires compile-time constraint assertions, runtime assertions, and `static_assert(test())`.
