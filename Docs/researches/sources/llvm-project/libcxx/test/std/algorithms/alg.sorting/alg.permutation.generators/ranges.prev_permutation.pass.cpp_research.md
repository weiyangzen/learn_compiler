# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.permutation.generators/ranges.prev_permutation.pass.cpp

## Purpose
This C++20 ranges test validates `std::ranges::prev_permutation` for iterator/sentinel and range overloads. It covers constraints, result type fields, exhaustive previous-permutation generation, comparator/projection support, sentinel variants, complexity, and constexpr execution.

## Important APIs/Data Structures
- `std::ranges::prev_permutation(I, S, Comp, Proj)` and range overload.
- `std::ranges::prev_permutation_result<I>`.
- Concepts `HasPrevPermutationIt` and `HasPrevPermutationR`.
- `adl::Iterator::TrackSwaps` for swap-count verification.

## Control Flow
Static assertions reject invalid bidirectional iterators/ranges, malformed sentinels, and non-sortable const iterators. Helper functions exhaust prefixes of a descending four-element array, verifying `.in`, `.found`, lexicographic decrease, reset to descending sorted order after exhaustion, and factorial counts. Explicit `test_one` cases cover empty, singleton, two-element, long, and exhausted ranges for iterator/sentinel and range overloads. Custom member comparator, projection, and swap complexity tests finish the coverage. `main` runs runtime and constexpr paths.

## Dependencies
Uses `<algorithm>`, `<array>`, `<cstddef>`, `<ranges>`, and libc++ test helper headers.

## Integration Points
The file verifies libc++'s ranges previous-permutation implementation and result struct semantics.

## Risks
Comparator/projection tests intentionally invert ordering; failures can indicate incorrect `std::invoke` or comparator polarity. Complexity checks constrain swap behavior.

## Test/Build Signals
Passing compile-time concept assertions and `static_assert(test())` indicate API and constexpr correctness; runtime asserts validate sequences and result metadata.
