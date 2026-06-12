# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/is.heap/is_heap.pass.cpp

## Purpose
This test validates default `std::is_heap` by cross-checking it against `std::is_heap_until` for many small binary ranges and constexpr cases.

## Important APIs/Data Structures
It exercises `std::is_heap(first,last)` and `std::is_heap_until(first,last)`, using raw pointers and `random_access_iterator<int*>`.

## Control Flow
`test` first checks empty and singleton ranges, then enumerates binary arrays of increasing lengths and asserts `is_heap(range)` is equivalent to `is_heap_until(range) == last`. `main` runs the test and C++20 constexpr assertions for one heap and one non-heap.

## Dependencies
Dependencies are `<algorithm>`, `<iterator>`, `<cassert>`, `test_macros.h`, and `test_iterators.h`.

## Integration Points
It covers the heap operations algorithm suite and validates `is_heap` consistency with the more informative `is_heap_until` implementation surface.

## Risks
The exhaustive arrays are hand-written, making the file large and maintenance-heavy. The test focuses on default less-than max-heap behavior and does not cover comparator overloads.

## Test/Build Signals
Passing signals include equivalence with `is_heap_until` for empty, singleton, and many binary arrays; random-access iterator support; and C++20 constexpr success.
