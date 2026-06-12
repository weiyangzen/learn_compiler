# Research: sources/llvm-project/libcxx/include/__algorithm/is_heap.h

## Purpose

`is_heap.h` implements `std::is_heap` as a boolean wrapper over the heap-violation locator.

## Important APIs/Data Structures

`is_heap` calls `std::__is_heap_until` with `__comp_ref_type`; the default overload uses `__less<>`. Visible declarations/signals in this header include `_RandomAccessIterator`, `_Compare`, `is_heap`, `__is_heap_until`.

## Control Flow

Control flow is delegated: if `__is_heap_until` returns `last`, the entire range satisfies the heap property.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/is_heap_until.h` and support headers `__config`.

## Integration Points

It is the public predicate counterpart to heap construction and mutation algorithms.

## Risks

Comparator callability and random-access iterator assumptions come from the underlying heap-until implementation.

## Test/Build Signals

Tests should cover empty/singleton ranges, valid heaps, first violation positions, custom comparators, and constexpr status.
