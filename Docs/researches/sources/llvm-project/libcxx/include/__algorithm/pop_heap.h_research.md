# Research: sources/llvm-project/libcxx/include/__algorithm/pop_heap.h

## Purpose

`pop_heap.h` implements `std::pop_heap`, moving the heap root to the end and restoring the remaining heap.

## Important APIs/Data Structures

`__pop_heap` uses `__floyd_sift_down`, `__sift_up`, iterator policies, and comparator references; public overloads use classic policy. Visible declarations/signals in this header include `_AlgPolicy`, `_Compare`, `_RandomAccessIterator`, `__pop_heap`, `__iter_move`, `move`, `pop_heap`.

## Control Flow

It stores/moves the root value, promotes a leaf path down, places the old root at `last-1`, then sifts the displaced value upward if needed.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/iterator_operations.h`, `__algorithm/push_heap.h`, `__algorithm/sift_down.h` and support headers `__assert`, `__config`, `__iterator/iterator_traits.h`, `__type_traits/is_assignable.h`, `__type_traits/is_constructible.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

It pairs with `push_heap`, `make_heap`, and sorting by repeated heap pops.

## Risks

Length one/two cases and move construction of the held top value are subtle; comparator violations break heap restoration.

## Test/Build Signals

Tests should cover short ranges, valid heap precondition, custom comparators, move-only values, duplicates, and postcondition with `is_heap` on the prefix.
