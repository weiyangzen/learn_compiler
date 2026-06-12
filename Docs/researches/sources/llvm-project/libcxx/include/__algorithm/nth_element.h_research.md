# Research: sources/llvm-project/libcxx/include/__algorithm/nth_element.h

## Purpose

`nth_element.h` implements `std::nth_element`, partitioning a random-access range so the nth element has its sorted-position value.

## Important APIs/Data Structures

Important helpers are `__nth_element_find_guard`, `__nth_element`, and `__nth_element_impl`, using sort helpers, iterator policies, debug randomization, and comparator wrappers. Visible declarations/signals in this header include `_Compare`, `_RandomAccessIterator`, `_AlgPolicy`, `__nth_element_find_guard`, `__comp`, `__nth_element`, `iter_swap`, `__nth_element_impl`, `nth_element`, `move`.

## Control Flow

Small ranges use swaps, sort3, or selection sort; larger ranges choose a median-of-three pivot, partition with guards, handle equal-element runs, and tail-iterate into the side containing `nth`.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/iterator_operations.h`, `__algorithm/sort.h` and support headers `__assert`, `__config`, `__debug_utils/randomize_range.h`, `__iterator/iterator_traits.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

It integrates with debug randomization to expose invalid assumptions and with sort internals for small partitions.

## Risks

Strict-weak-order violations can trigger bounds assertions; equal-heavy ranges, pivot movement, and no-swap already-partitioned checks are subtle.

## Test/Build Signals

Tests should cover nth at begin/middle/end, duplicates/equal ranges, adversarial ordering, custom comparators, invalid-comparator debug assertions, and randomized debug mode.
