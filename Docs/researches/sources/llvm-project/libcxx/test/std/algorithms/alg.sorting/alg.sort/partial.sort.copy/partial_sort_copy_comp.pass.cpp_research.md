# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/partial.sort.copy/partial_sort_copy_comp.pass.cpp

## Purpose
This test verifies `std::partial_sort_copy` with an explicit comparator. It uses `std::greater<T>` to ensure the algorithm copies the largest values in descending order and returns the correct output iterator.

## Important APIs/data structures
The important API is `std::partial_sort_copy(first, last, out_first, out_last, std::greater<T>())`. The templated `test<T, Iter, OutIter>` covers raw pointers and libc++ random-access iterator wrappers, with `MoveOnly` as a C++11-and-later value type.

## Control flow
After a no-op comparator call in `main`, the test template loops over input size and output capacity from zero to fourteen. It validates return position, descending sortedness, full-output permutation when possible, and a count property showing that fewer than `m` unselected input elements are greater than the last output element. A fixed five-element case expects `5, 4, 3`.

## Dependencies
Depends on `<algorithm>`, `<cassert>`, `<functional>`, `test_macros.h`, `test_iterators.h`, and `MoveOnly.h`. C++20 constexpr checks mirror the runtime instantiations.

## Integration points
This complements the non-comparator partial-sort-copy test by ensuring comparator forwarding and polarity are honored for both raw and wrapped random-access output iterators.

## Risks
The key risks are ignoring the comparator, using `operator<` in the output ordering, or mishandling move-only destination construction. The fixed source pattern limits coverage of all possible duplicate distributions.

## Test/build signals
Signals are runtime `assert`s plus C++20 `static_assert` instantiations. There are no lit `UNSUPPORTED` lines, so it participates across supported language modes with feature-gated move-only/constexpr sections.
