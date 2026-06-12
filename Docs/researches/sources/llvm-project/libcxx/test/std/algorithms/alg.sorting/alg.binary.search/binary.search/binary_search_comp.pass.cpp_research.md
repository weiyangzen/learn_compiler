# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.binary.search/binary.search/binary_search_comp.pass.cpp

## Purpose
This test validates comparator-taking `std::binary_search` over ranges sorted with a custom descending comparator.

## Important APIs/Data Structures
It exercises `std::binary_search(first,last,value,comp)` using `std::greater<int>` at runtime and a constexpr `lt` helper for C++20 compile-time checks.

## Control Flow
`main` probes prefixes of a descending even-number array and checks expected found results. The templated test creates a duplicate-heavy vector, sorts it with `std::greater<int>`, verifies all repeated values are found, and checks out-of-domain values are absent across iterator categories.

## Dependencies
Dependencies are `<algorithm>`, `<functional>`, `<vector>`, `<cassert>`, `<cstddef>`, `test_macros.h`, and `test_iterators.h`.

## Integration Points
It complements the default binary-search test by ensuring libc++ forwards comparators consistently through all iterator categories.

## Risks
Only `std::greater<int>` is used for runtime comparator behavior, so heterogeneous or stateful comparators are not covered here. Complexity is not measured.

## Test/Build Signals
Passing signals include correct descending-order search results, compatibility with forward/bidirectional/random-access/raw pointer iterators, and constexpr success for comparator overloads.
