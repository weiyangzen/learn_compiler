# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/pop.heap/pop_heap_comp.pass.cpp

## Purpose
Tests `std::pop_heap(first, last, comp)` with `std::greater<T>`, validating min-heap removal behavior.

## Important APIs/Data Structures
Uses comparator-based `std::pop_heap`, `std::is_heap`, `std::min_element`, `std::is_permutation`, `std::is_sorted`, `MoveOnly`, and random-access iterator adapters.

## Control Flow
The test repeatedly pops from a valid min-heap prefix, confirming the remaining prefix is still a min-heap and that the root is the minimum. A five-element case verifies exact removal order.

## Dependencies
Depends on `<functional>`, `test_macros.h`, `test_iterators.h`, and `MoveOnly.h`.

## Integration Points
Ensures comparator-aware heap removal works consistently with sorted output and move-only element operations.

## Risks
Comparator inversion can make root/minimum assertions subtle. As with the default test, invalid empty-range behavior is covered elsewhere.

## Test/Build Signals
Runtime assertions cover pointer and adapter iterators; C++20 adds constexpr validation.
