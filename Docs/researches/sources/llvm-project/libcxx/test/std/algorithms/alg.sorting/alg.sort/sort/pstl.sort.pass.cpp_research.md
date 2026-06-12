# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/sort/pstl.sort.pass.cpp

## Purpose
This PSTL test validates execution-policy overloads of `std::sort`, both default and comparator forms. It covers empty, small, duplicate-heavy, already-sorted, reversed, repeating, and larger shuffled ranges.

## Important APIs/data structures
The central API calls are `std::sort(policy, first, last)` and `std::sort(policy, first, last, std::greater{})`. `Test<Iter>` is instantiated through `types::random_access_iterator_list<int*>` and `TestIteratorWithPolicies` for all supported policies.

## Control flow
For each policy/iterator pair, the test sorts local arrays and compares them with expected arrays using `std::equal`. It separately checks empty and accidentally single-element style bounds, two- and three-element ranges, longer duplicates, presorted and reversed data, repeating patterns, and descending comparator output. When random devices are available, it shuffles a 300-element vector and verifies it sorts back to the iota sequence.

## Dependencies
Depends on `<algorithm>`, `<cassert>`, `<functional>`, `<numeric>`, `<random>`, `<vector>`, and libc++ PSTL policy/iterator/type-list support headers. It is disabled before C++17 and when incomplete PSTL is unavailable.

## Integration points
This file is the main PSTL smoke/regression test for `sort` dispatch over random-access iterators. It ensures policy overloads preserve basic sequential semantics and comparator forwarding.

## Risks
Policy implementations may choose different backends; this test catches semantic errors but not stability, complexity, or data-race properties. The single-element block passes an empty subrange, so true one-element behavior is mostly covered by adjacent cases rather than that specific block.

## Test/build signals
Runtime success under lit requires all assertions for every policy and iterator type to pass. Random large-range coverage is compiled out when `TEST_HAS_NO_RANDOM_DEVICE` is set.
