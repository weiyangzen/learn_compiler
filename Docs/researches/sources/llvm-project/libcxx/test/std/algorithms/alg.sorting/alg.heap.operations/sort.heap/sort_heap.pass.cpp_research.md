# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/sort.heap/sort_heap.pass.cpp

## Purpose
Tests classic `std::sort_heap(first, last)` with default ordering.

## Important APIs/Data Structures
Uses `std::make_heap`, `std::sort_heap`, `std::is_sorted`, `std::is_permutation`, `std::copy`, `MoveOnly`, and `random_access_iterator`.

## Control Flow
The templated test heapifies prefixes of a fixed 15-value sequence, sorts each heap, validates sortedness and permutation preservation, then restores input. A five-element block confirms exact ascending order.

## Dependencies
Depends on libc++ test macros, iterator adapters, and `MoveOnly.h`.

## Integration Points
Connects heap construction to heap sorting in the classic algorithm path and verifies move-only behavior.

## Risks
The file includes `test_macros.h` and `test_iterators.h` twice, which is harmless but noisy. It assumes `make_heap` correctness to set up most test cases.

## Test/Build Signals
Runtime for raw pointers and wrapped iterators; MoveOnly in C++11+; constexpr checks in C++20+.
