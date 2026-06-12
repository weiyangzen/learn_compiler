# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.permutation.generators/next_permutation.pass.cpp

## Purpose
This legacy algorithm test validates `std::next_permutation` with default ordering. It ensures all permutations are generated in lexicographically increasing order for subranges of varying length, with correct exhaustion behavior and constexpr support in C++20.

## Important APIs/Data Structures
- `std::next_permutation(first, last)`.
- Local `factorial` helper used to verify the exact number of generated permutations.
- Iterator variants: `bidirectional_iterator`, `random_access_iterator`, and raw pointers.
- `std::lexicographical_compare` checks monotonic permutation progression.

## Control Flow
`test<Iter>` starts from `{1,2,3,4,5,6}` and, for every prefix length from 0 through 6, repeatedly calls `next_permutation`. Before each call it saves the previous prefix, then asserts a found next permutation is lexicographically greater and an exhausted range is reset to lexicographically smaller order. The number of calls must equal `factorial(e)` for the prefix length. `main` runs all iterator variants and C++20 `static_assert`s.

## Dependencies
Includes `<algorithm>`, `<cassert>`, `<cstdio>`, and libc++ test macros/iterators.

## Integration Points
The file validates libc++'s classic permutation generator for bidirectional and stronger iterators.

## Risks
The factorial count gives broad coverage but only for small prefixes. The test depends on the algorithm resetting to the first permutation after exhaustion.

## Test/Build Signals
Runtime assertions cover ordering and count. C++20 compile-time assertions verify constexpr support.
