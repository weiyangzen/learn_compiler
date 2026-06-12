# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.permutation.generators/prev_permutation_comp.pass.cpp

## Purpose
This test validates `std::prev_permutation` with a custom comparator, using `std::greater<int>` to reverse the ordering relation.

## Important APIs/Data Structures
- `std::prev_permutation(first, last, comp)`.
- Comparator alias `C = std::greater<int>`.
- `factorial` and comparator-aware `std::lexicographical_compare`.
- Bidirectional, random-access, and raw pointer iterator categories.

## Control Flow
`test<Iter>` starts from ascending data, because descending comparator treats it as the highest initial ordering. For every prefix length, it repeatedly calls `prev_permutation` with `C()`, validates comparator-relative lexicographic movement, and checks the number of generated states against `factorial(e)`. `main` executes runtime and C++20 constexpr variants.

## Dependencies
Uses `<algorithm>`, `<functional>`, `<cassert>`, `<cstdio>`, and libc++ test helpers.

## Integration Points
The file covers the comparator overload for the classic previous-permutation algorithm.

## Risks
All progression checks are comparator-relative; incorrect comparator forwarding would appear as count or lexicographic assertion failures.

## Test/Build Signals
Passing runtime assertions indicate correct comparator semantics. `static_assert`s provide constexpr build signals for C++20 and later.
