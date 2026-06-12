# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.nonmodifying/alg.count/ranges.count.pass.cpp

## Purpose
This C++20 ranges test validates `std::ranges::count` for iterator/sentinel and range overloads, constraints, projections, difference types, immobile values, and `vector<bool>` optimized paths.

## Important APIs/Data Structures
The APIs are `std::ranges::count(first,last,value,proj)` and `std::ranges::count(range,value,proj)`. Concepts `HasCountIt` and `HasCountR` validate input requirements and equality comparability. A custom `DiffTypeIterator` checks that the algorithm returns `iter_difference_t`.

## Control Flow
`test_iterators` covers simple, empty, single-element, no-match, multiple-match, and all-match cases for both overloads. `test()` expands iterator categories, then checks pointer-returning projections, member-pointer invoke, non-movable equality values, custom difference type, and extensive `vector<bool>` bit-count cases with custom `sized_allocator` storage types.

## Dependencies
It includes `<algorithm>`, `<array>`, `<cstddef>`, `<cstdint>`, `<ranges>`, `<vector>`, and helper headers `sized_allocator.h`, `almost_satisfies_types.h`, and `test_iterators.h`.

## Integration Points
This file protects both ranges algorithm conformance and libc++ `vector<bool>` specialization behavior for C++20 ranges.

## Risks
The bit-count sweep is constexpr-heavy and depends on implementation-allowed optimization behavior being functionally identical.

## Test/Build Signals
C++03 through C++17 are unsupported. Extra constexpr flags raise step and operation limits. `main` runs runtime and `static_assert(test())`.
