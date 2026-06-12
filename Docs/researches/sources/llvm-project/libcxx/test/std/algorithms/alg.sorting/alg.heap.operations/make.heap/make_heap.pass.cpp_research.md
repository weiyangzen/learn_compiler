# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/make.heap/make_heap.pass.cpp

## Purpose
Validates classic `std::make_heap(first, last)` with the default comparator for raw pointers, test random-access iterators, and move-only values.

## Important APIs/Data Structures
Uses `std::make_heap`, `std::is_heap`, `std::is_permutation`, `std::pop_heap`, `std::copy`, `MoveOnly`, and `random_access_iterator`.

## Control Flow
The templated `test<T, Iter>()` heapifies prefixes of a 15-element sequence, verifies heap property and permutation preservation, then restores the prefix. A focused block heapifies five values and repeatedly pops to confirm descending removal order.

## Dependencies
Depends on `test_macros.h`, `test_iterators.h`, and `MoveOnly.h`.

## Integration Points
Checks mutation semantics for classic heap construction and its compatibility with `pop_heap` and move-only element support.

## Risks
Expected heap shape is not asserted for all prefixes, only the heap property and permutation. Behavior that still forms a heap but changes implementation shape remains allowed.

## Test/Build Signals
Runtime assertions run for `int` and, in C++11+, `MoveOnly`; C++20 adds `static_assert` constexpr coverage.
