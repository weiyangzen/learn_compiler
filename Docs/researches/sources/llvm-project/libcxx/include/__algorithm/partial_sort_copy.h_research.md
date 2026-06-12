# Research: sources/llvm-project/libcxx/include/__algorithm/partial_sort_copy.h

## Purpose

`partial_sort_copy.h` implements `std::partial_sort_copy`, copying sorted smallest elements from an input range into a bounded output range.

## Important APIs/Data Structures

`__partial_sort_copy` fills the result range, heap-selects better candidates, sorts the result heap, and returns the output end reached. Visible declarations/signals in this header include `_AlgPolicy`, `_Compare`, `_InputIterator`, `_Sentinel1`, `_RandomAccessIterator`, `_Sentinel2`, `_Proj1`, `_Proj2`, `__partial_sort_copy`, `__make_projected`, `__invoke`, `move`, `partial_sort_copy`, `__identity`.

## Control Flow

It first copies until input or output is exhausted; if output has capacity, it maintains a max heap of selected values while scanning remaining input.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/iterator_operations.h`, `__algorithm/make_heap.h`, `__algorithm/make_projected.h`, `__algorithm/sift_down.h`, `__algorithm/sort_heap.h` and support headers `__config`, `__functional/identity.h`, `__iterator/iterator_traits.h`, `__type_traits/invoke.h`, `__type_traits/is_callable.h`, `__utility/move.h`, `__utility/pair.h`, `__undef_macros`.

## Integration Points

It composes copy, heap, and sort-heap logic for non-mutating top-k selection.

## Risks

Output capacity zero, projection of input into output value types, and comparator consistency across copied values are important risks.

## Test/Build Signals

Tests should cover short input, short output, zero output, duplicates, custom comparators, and returned output iterator.
