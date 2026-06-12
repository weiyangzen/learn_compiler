# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.sort/stable.sort/stable_sort_comp.pass.cpp

## Purpose
This test verifies `std::stable_sort` with a custom comparator. It focuses on stability for equivalent comparator keys and move-only smart pointer sorting, with C++26 constexpr coverage where available.

## Important APIs/data structures
Important types are `indirect_less`, `first_only`, and `Pair`. The main APIs are `std::stable_sort(first, last, first_only())` for pair keys and `std::stable_sort(first, last, indirect_less())` for `std::unique_ptr<int>`.

## Control flow
`test` generates a sawtooth vector of pairs where `.first` is the sort key and `.second` tracks generation order. It stable-sorts sawtooth input and a runtime-only variant with shuffled equivalent-key blocks, asserting the final sequence is sorted. A C++11 block sorts unique pointers by pointee value and checks the first results.

## Dependencies
Depends on `<algorithm>`, `<functional>`, `<vector>`, `<random>`, `<cassert>`, `<cstddef>`, `<memory>`, `<utility>`, and `test_macros.h`. Lit supplies high constexpr operation limits for C++26 evaluation.

## Integration points
This complements the default stable-sort test by guarding comparator-based stability and move-only element support.

## Risks
It validates stable ordering indirectly via `std::is_sorted` on pairs; the shuffled equivalent-key block is the targeted stability regression case. Runtime-only shuffling means that part is not constexpr-tested.

## Test/build signals
Runtime `assert`s always run. `static_assert(test())` is enabled for C++26 and later.
