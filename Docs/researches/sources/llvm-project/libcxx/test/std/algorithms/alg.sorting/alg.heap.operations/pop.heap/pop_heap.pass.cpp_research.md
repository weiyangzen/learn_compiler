# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/pop.heap/pop_heap.pass.cpp

## Purpose
Tests classic `std::pop_heap(first, last)` with default max-heap ordering.

## Important APIs/Data Structures
Uses `std::pop_heap`, `std::is_heap`, `std::max_element`, `std::is_permutation`, `std::is_sorted`, `MoveOnly`, and `random_access_iterator`.

## Control Flow
The templated test starts from a known heap and repeatedly pops shorter prefixes, checking that the remaining prefix stays a heap, the root remains the maximum, and the whole array remains a permutation. Final output must be sorted.

## Dependencies
Uses libc++ test macros, iterator adapters, and `MoveOnly.h`.

## Integration Points
Exercises heap removal semantics and establishes compatibility with move-only values and random-access iterator wrappers.

## Risks
`pop_heap` has a non-empty precondition; this test only uses valid non-empty prefixes. Invalid usage is covered by separate hardening tests.

## Test/Build Signals
Runtime for `int` and MoveOnly in C++11+; constexpr static assertions in C++20+.
