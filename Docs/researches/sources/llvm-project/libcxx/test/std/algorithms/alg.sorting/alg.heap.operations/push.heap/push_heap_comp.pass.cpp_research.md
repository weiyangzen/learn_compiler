# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/push.heap/push_heap_comp.pass.cpp

## Purpose
Tests comparator-based `std::push_heap(first, last, comp)` using `std::greater<T>` for min-heap ordering.

## Important APIs/Data Structures
Uses `std::push_heap`, `std::is_heap`, `std::is_permutation`, `std::greater<T>`, `MoveOnly`, and test random-access iterators.

## Control Flow
The test incrementally extends heap prefixes and verifies comparator-specific heap ordering. A five-element block checks the root after each push under the reversed comparator.

## Dependencies
Includes `<functional>` and libc++ helper headers for macros, iterator wrappers, and move-only values.

## Integration Points
Confirms comparator forwarding in classic push-heap logic and its behavior with non-copyable movable values.

## Risks
The test assumes valid heap prefixes and does not cover malformed input. Root assertions are concise but depend on comparator orientation.

## Test/Build Signals
Runtime for `int` and C++11+ `MoveOnly`; C++20 static assertions validate constexpr execution.
