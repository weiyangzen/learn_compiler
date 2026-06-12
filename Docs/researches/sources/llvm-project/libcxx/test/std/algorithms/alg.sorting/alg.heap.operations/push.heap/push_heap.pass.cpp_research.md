# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/push.heap/push_heap.pass.cpp

## Purpose
Validates classic `std::push_heap(first, last)` for default max-heap ordering.

## Important APIs/Data Structures
Uses `std::push_heap`, `std::is_heap`, `std::is_permutation`, `MoveOnly`, and `random_access_iterator`.

## Control Flow
The templated test grows a heap prefix from size 1 through 14, calling `push_heap` after each append and verifying heap property and permutation preservation. A focused five-element sequence checks root values after each push.

## Dependencies
Depends on `test_macros.h`, `test_iterators.h`, and `MoveOnly.h`.

## Integration Points
Exercises incremental heap construction and move-only compatibility in the classic algorithm path.

## Risks
`push_heap` assumes the range excluding the last element is already a heap; this test arranges that incrementally but does not test invalid preconditions.

## Test/Build Signals
Runtime tests run for raw pointers and wrapped random-access iterators; C++20 adds constexpr assertions.
