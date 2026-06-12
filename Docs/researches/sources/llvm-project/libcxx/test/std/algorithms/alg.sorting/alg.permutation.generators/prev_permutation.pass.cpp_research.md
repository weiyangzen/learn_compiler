# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.permutation.generators/prev_permutation.pass.cpp

## Purpose
This test validates `std::prev_permutation` with default ordering. It checks that permutations are generated in lexicographically decreasing order and reset correctly after the first permutation is reached.

## Important APIs/Data Structures
- `std::prev_permutation(first, last)`.
- Local constexpr-capable `factorial` helper.
- `std::lexicographical_compare` for comparing previous and current prefixes.
- Bidirectional, random-access, and raw pointer iterator wrappers.

## Control Flow
Starting from `{6,5,4,3,2,1}`, `test<Iter>` visits every prefix length. It repeatedly calls `prev_permutation`, checks that found permutations are lexicographically smaller than the saved previous range and that exhaustion resets to lexicographically larger ordering, then asserts the call count equals the factorial of the prefix length. `main` runs all iterator categories and C++20 constexpr checks.

## Dependencies
Includes standard algorithm/assert headers, `<cstdio>`, and libc++ test macro/iterator helpers.

## Integration Points
The file is part of the classic permutation generator conformance tests.

## Risks
The small fixed range gives exhaustive factorial coverage only up to length six. It relies on standard reset behavior after exhaustion.

## Test/Build Signals
Runtime assertions and C++20 `static_assert`s validate behavior and constexpr execution.
