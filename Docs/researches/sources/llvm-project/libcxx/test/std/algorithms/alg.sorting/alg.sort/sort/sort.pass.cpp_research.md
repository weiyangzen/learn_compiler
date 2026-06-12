# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/sort/sort.pass.cpp

## Purpose
This long-running legacy test stress-tests `std::sort` without a comparator. It combines exhaustive small permutations, larger pattern-based tests, pointer sorting, and an adversarial quicksort input designed to expose quadratic behavior.

## Important APIs/data structures
Important helpers include `test_sort_helper`, recursive `test_sort_driver_driver`, `test_larger_sorts`, `test_pointer_sort`, and `AdversaryComparator`. The main API is `std::sort(first, last)` on `std::vector`, `std::deque`, pointer arrays, and vectors of `std::pair<int, int>`.

## Control flow
`run_sort_tests` checks a null range, exhaustively generates small multiset arrangements up to length eight, and runs larger sawtooth, random, sorted, reverse-sorted, swapped-half, and reverse-swapped patterns for several sizes. `test_pointer_sort` sorts pointers by address. `test_adversarial_quicksort` constructs McIlroy-style adversarial comparisons over a vector of indices and verifies the induced values sort successfully.

## Dependencies
Depends on `<algorithm>`, `<iterator>`, `<numeric>`, `<random>`, `<cassert>`, `<vector>`, `<deque>`, `<utility>`, and `test_macros.h`. Lit marks it `REQUIRES: long_tests` because it is intentionally slow.

## Integration points
This is a high-signal regression test for libc++'s production `sort` implementation, especially changes to pivot selection, partitioning, and optimized paths for arithmetic and non-arithmetic random-access containers.

## Risks
Its recursive exhaustive generator and adversarial `1 << 20` case are expensive. Failures may be timeouts on constrained platforms as well as correctness bugs. The test validates sortedness and permutation but not the exact comparison count.

## Test/build signals
Build/run is gated by `long_tests`. Passing requires all assertions across vector, deque, pair-vector, pointer, and adversarial cases.
