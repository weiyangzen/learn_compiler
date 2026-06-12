# Research: sources/llvm-project/libcxx/include/__algorithm/partition.h

## Purpose

`partition.h` implements `std::partition`, rearranging a range so predicate-true elements precede predicate-false elements.

## Important APIs/Data Structures

Internal overloads dispatch by iterator category for forward versus bidirectional iterators; public `partition` forwards the predicate. Visible declarations/signals in this header include `_Predicate`, `_AlgPolicy`, `_ForwardIterator`, `_Sentinel`, `_BidirectionalIterator`, `_IterCategory`, `__partition_impl`, `__pred`, `iter_swap`, `move`, `__partition`, `partition`.

## Control Flow

Forward partition finds the first false element then scans forward swapping in later true elements; bidirectional partition scans inward from both ends and swaps misplaced elements.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/iterator_operations.h` and support headers `__config`, `__iterator/iterator_traits.h`, `__type_traits/remove_cvref.h`, `__utility/move.h`, `__utility/pair.h`, `__undef_macros`.

## Integration Points

It is a mutating building block for selection and grouping algorithms.

## Risks

The algorithm is unstable by design; predicate side effects, proxy swaps, and iterator-category dispatch are the main risks.

## Test/Build Signals

Tests should cover all true/all false, mixed ranges, forward-only and bidirectional iterators, proxy iterators, and returned partition point.
