# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.permutation.generators/ranges.next_permutation.pass.cpp

## Purpose
This C++20 ranges test verifies `std::ranges::next_permutation` iterator/sentinel and range overloads. It checks constraints, result type, exhaustive permutation progression, comparator/projection support, sentinel variants, swap complexity, and constexpr behavior.

## Important APIs/Data Structures
- `std::ranges::next_permutation(I, S, Comp, Proj)` and `std::ranges::next_permutation(R&&, Comp, Proj)`.
- `std::ranges::next_permutation_result<I>` with `in` and `found`.
- Concepts `HasNextPermutationIt` and `HasNextPermutationR`.
- `adl::Iterator::TrackSwaps` counts swaps for the complexity assertion.

## Control Flow
Static assertions reject non-bidirectional, non-decrementable, bad-sentinel, and non-sortable const iterators/ranges. Helper functions exhaustively generate all permutations for prefixes of a four-element array, checking result `.in`, `.found`, lexicographic progression, exhaustion sorting, and factorial counts for both overload forms. `test_one` covers explicit empty, singleton, two-element, long, and exhausted cases across iterator/sentinel combinations. Additional sections test custom member comparator, projection via negation, and at-most half-range swap complexity. `main` runs runtime and constexpr checks.

## Dependencies
Includes `<algorithm>`, `<array>`, `<cstddef>`, `<ranges>`, and libc++ `almost_satisfies_types.h`/`test_iterators.h`.

## Integration Points
The file targets libc++'s ranges permutation generator and its result-object API.

## Risks
The test assumes the standard exhaustion behavior: returning `found == false` and sorting to the first permutation. Swap-count checks are sensitive to implementation efficiency but reflect the complexity requirement.

## Test/Build Signals
Static assertions cover concepts and constexpr behavior. Runtime assertions validate result fields, output sequences, and complexity.
