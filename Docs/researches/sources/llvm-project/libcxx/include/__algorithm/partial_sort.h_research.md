# Research: sources/llvm-project/libcxx/include/__algorithm/partial_sort.h

## Purpose

`partial_sort.h` implements `std::partial_sort`, sorting the prefix `[first,middle)` as the smallest selected elements.

## Important APIs/Data Structures

`__partial_sort_impl` uses `__make_heap`, `__sift_down`, and `__sort_heap`; `__partial_sort` adds debug randomization. Visible declarations/signals in this header include `_AlgPolicy`, `_Compare`, `_RandomAccessIterator`, `_Sentinel`, `__partial_sort_impl`, `__comp`, `iter_swap`, `move`, `__partial_sort`, `partial_sort`.

## Control Flow

It builds a heap over the output prefix, scans the suffix swapping in smaller elements, restores the heap, then sorts the heap prefix.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/iterator_operations.h`, `__algorithm/make_heap.h`, `__algorithm/sift_down.h`, `__algorithm/sort_heap.h` and support headers `__config`, `__debug_utils/randomize_range.h`, `__iterator/iterator_traits.h`, `__type_traits/is_assignable.h`, `__type_traits/is_constructible.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

It depends on heap primitives and is used when only a sorted top-k prefix is required.

## Risks

The empty-prefix case must still return the advanced last iterator; comparator violations affect heap and final ordering.

## Test/Build Signals

Tests should cover empty prefix, full sort equivalence, small middle values, duplicates, custom comparators, and debug randomization effects.
