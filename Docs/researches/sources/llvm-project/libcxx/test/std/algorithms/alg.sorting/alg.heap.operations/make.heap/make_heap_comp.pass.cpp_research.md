# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/make.heap/make_heap_comp.pass.cpp

## Purpose
Tests `std::make_heap(first, last, comp)` with `std::greater<T>`, validating min-heap construction.

## Important APIs/Data Structures
Uses `std::make_heap`, `std::is_heap`, `std::is_permutation`, `std::pop_heap`, `std::greater<T>`, `MoveOnly`, and `random_access_iterator`.

## Control Flow
`test<T, Iter>()` repeatedly heapifies prefixes, validates comparator-specific heap status and permutation preservation, and resets data. A five-element scenario then pops elements to confirm increasing removal order under `greater`.

## Dependencies
Includes `<functional>` in addition to standard heap headers and libc++ test helpers.

## Integration Points
Exercises comparator forwarding in classic heap construction and confirms consistency with comparator-based `pop_heap`.

## Risks
Comparator inversion makes expected pop order easy to misread. The test does not enforce one canonical internal heap layout except through the pop sequence.

## Test/Build Signals
Runtime for pointer and test iterator forms; MoveOnly in C++11+; constexpr assertions in C++20+.
