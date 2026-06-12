# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.sorting/alg.heap.operations/sort.heap/sort_heap_comp.pass.cpp

## Purpose
Tests `std::sort_heap(first, last, comp)` with `std::greater<T>`, producing descending sorted output from a min-heap.

## Important APIs/Data Structures
Uses comparator-based `std::make_heap`, `std::sort_heap`, `std::is_sorted`, `std::is_permutation`, `MoveOnly`, and `random_access_iterator`.

## Control Flow
For each prefix, the test creates a comparator-specific heap, sorts it with the same comparator, checks descending sortedness and permutation preservation, then restores data. A five-element scenario checks exact descending order.

## Dependencies
Uses libc++ macro/iterator helpers and `MoveOnly.h`.

## Integration Points
Validates comparator forwarding across heap construction and heap sorting in classic algorithms.

## Risks
Duplicate includes mirror the non-comparator file. The setup depends on `make_heap` with the same comparator, so a shared comparator bug could affect both setup and action.

## Test/Build Signals
Runtime across pointer/adapter and MoveOnly configurations; C++20 constexpr static assertions.
