# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.binary.search/equal.range/equal_range_comp.pass.cpp

## Purpose
This test validates comparator-taking `std::equal_range` over descending sorted ranges using `std::greater<int>`.

## Important APIs/Data Structures
It exercises `std::equal_range(first,last,value,comp)` and validates the returned `std::pair<Iter,Iter>` using comparator-based partition invariants.

## Control Flow
The helper checks that elements before the first iterator compare greater than the value, elements from the first no longer do, elements before the second are not less under the reversed ordering, and elements after the second compare after the value. `main` covers all prefixes of a small descending array and duplicate-heavy vectors.

## Dependencies
Dependencies are `<algorithm>`, `<functional>`, `<vector>`, `<cassert>`, `<cstddef>`, `test_macros.h`, and `test_iterators.h`.

## Integration Points
It complements default equal-range coverage and ensures comparator forwarding is consistent for all forward-capable iterator categories.

## Risks
Only `std::greater<int>` is exercised at runtime. It does not test stateful or heterogeneous comparators.

## Test/Build Signals
Passing signals include comparator-based lower/upper partition correctness, duplicate handling in descending order, iterator-category coverage, and C++20 constexpr success.
