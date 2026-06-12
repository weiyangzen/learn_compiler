# Research: sources/llvm-project/libcxx/include/__algorithm/is_heap_until.h

## Purpose

`is_heap_until.h` finds the first iterator position where the heap property no longer holds.

## Important APIs/Data Structures

`__is_heap_until` and public `is_heap_until` use random-access indexing, `__comp_ref_type`, and `__less<>` defaults. Visible declarations/signals in this header include `_Compare`, `_RandomAccessIterator`, `__is_heap_until`, `__comp`, `is_heap_until`.

## Control Flow

Starting at child index 1, it compares each child against its parent `(child - 1) / 2` and returns the first child that outranks the parent.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h` and support headers `__config`, `__iterator/iterator_traits.h`.

## Integration Points

Heap validation algorithms use this as the diagnostic primitive behind `is_heap`.

## Risks

It requires random-access iterators and a strict comparator; invalid comparators can make parent-child checks meaningless.

## Test/Build Signals

Tests should verify returned iterator for left/right child violations, complete heaps, custom greater-style heaps, and short ranges.
