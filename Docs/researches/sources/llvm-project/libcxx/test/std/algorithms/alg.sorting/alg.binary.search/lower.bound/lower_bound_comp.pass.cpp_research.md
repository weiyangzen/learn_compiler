# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.binary.search/lower.bound/lower_bound_comp.pass.cpp

## Purpose
This test validates comparator-taking `std::lower_bound` over descending ranges sorted with `std::greater<int>`.

## Important APIs/Data Structures
It exercises `std::lower_bound(first,last,value,comp)` and checks comparator-based partition invariants.

## Control Flow
The helper asserts that elements before the returned iterator satisfy `greater(element,value)` and elements from the iterator onward do not. `main` covers every prefix of a small descending array and duplicate-heavy descending vectors across forward-capable iterators.

## Dependencies
Dependencies are `<algorithm>`, `<functional>`, `<vector>`, `<cassert>`, `<cstddef>`, `test_macros.h`, and `test_iterators.h`.

## Integration Points
It complements default lower-bound coverage and verifies custom comparator dispatch in the legacy binary-search family.

## Risks
Runtime comparator coverage is limited to `std::greater<int>`. It does not exercise stateful, transparent, or heterogeneous comparators.

## Test/Build Signals
Passing signals include correct descending lower-bound partitions, prefix edge cases, duplicate handling, iterator-category coverage, and C++20 constexpr success.
