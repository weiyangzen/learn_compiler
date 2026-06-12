# Research: sources/llvm-project/libcxx/include/__algorithm/push_heap.h

## Purpose

`push_heap.h` implements `std::push_heap`, restoring heap order after a new element is appended.

## Important APIs/Data Structures

`__sift_up` and `push_heap` use random-access parent indexing, iterator policies, and comparator references. Visible declarations/signals in this header include `_AlgPolicy`, `_Compare`, `_RandomAccessIterator`, `__sift_up`, `__comp`, `__t`, `__iter_move`, `move`, `__push_heap`, `push_heap`.

## Control Flow

For length greater than one, it compares the last element against ancestors and moves it upward until the heap property is restored.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/iterator_operations.h` and support headers `__config`, `__iterator/iterator_traits.h`, `__type_traits/is_assignable.h`, `__type_traits/is_constructible.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

It complements `pop_heap` and `make_heap` for incremental heap maintenance.

## Risks

The input prefix before the last element must already be a heap; parent-index arithmetic and move assignment of the promoted value are important.

## Test/Build Signals

Tests should cover append smallest/largest/equal elements, custom comparators, move-only values, short ranges, and `is_heap` postconditions.
