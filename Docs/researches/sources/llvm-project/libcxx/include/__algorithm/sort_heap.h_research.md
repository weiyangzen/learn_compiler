# Research: sources/llvm-project/libcxx/include/__algorithm/sort_heap.h

## Purpose
Implements `std::sort_heap`, converting an existing heap range into sorted order.

## Important APIs/Data Structures
Defines internal `__sort_heap` and public comparator/default overloads. Important structures are random-access iterators, comparator reference wrapper `__comp_ref_type`, and heap length difference type.

## Control Flow
The public overload forwards to `__sort_heap<_ClassicAlgPolicy>`. The internal function repeatedly calls `__pop_heap` on the shrinking heap, decrementing `last` and the heap length until one element remains, then runs a debug strict-weak-ordering sorted check.

## Dependencies
Depends on comparator helpers, comparator reference type, iterator operations, `pop_heap`, strict ordering debug checks, iterator traits, construct/assign traits, and move.

## Integration Points
Part of the heap algorithm family and relies on `pop_heap` and the heap precondition established by `make_heap` or caller code. It is also used indirectly by sorting and partial sorting algorithms.

## Risks
Requires the input to already satisfy the heap property; otherwise output is not meaningful. Comparator references must avoid copies with stateful comparators. Shrinking boundary arithmetic is the main implementation edge.

## Test/Build Signals
Tests should cover custom comparators, empty/single heaps, duplicate values, invalid comparator debug checks, and integration with `make_heap` followed by `sort_heap`.
