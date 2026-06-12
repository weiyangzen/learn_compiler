# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.permutation.generators/next_permutation_comp.pass.cpp

## Purpose
This test validates the comparator overload of `std::next_permutation`, using `std::greater<int>` to generate permutations under descending-order comparison.

## Important APIs/Data Structures
- `std::next_permutation(first, last, comp)`.
- `std::greater<int>` comparator alias `C`.
- `factorial` helper and `std::lexicographical_compare` with comparator.
- Bidirectional, random-access, and raw pointer iterators.

## Control Flow
`test<Iter>` initializes data in descending order and iterates over every prefix length. It repeatedly calls the comparator overload, checks comparator-relative lexicographic progression before and after exhaustion, and verifies the count equals `factorial(e)`. `main` runs iterator wrappers and C++20 constexpr assertions.

## Dependencies
Includes `<algorithm>`, `<functional>`, `<cassert>`, `<cstdio>`, and libc++ test helper headers.

## Integration Points
This file covers the classic `next_permutation` comparator overload in libc++.

## Risks
Comparator-relative lexicographic checks must consistently pass `C()`; otherwise the assertions would accidentally test natural ordering.

## Test/Build Signals
Passing assertions confirm ordering/count behavior. `static_assert` paths provide C++20 constexpr coverage.
