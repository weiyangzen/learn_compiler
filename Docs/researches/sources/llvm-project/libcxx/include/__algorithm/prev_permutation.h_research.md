# Research: sources/llvm-project/libcxx/include/__algorithm/prev_permutation.h

## Purpose

`prev_permutation.h` implements `std::prev_permutation`, transforming a bidirectional range to the previous lexicographic ordering.

## Important APIs/Data Structures

`__prev_permutation` returns `__prev_permutation_result<iterator>`; public overloads expose the boolean result. Visible declarations/signals in this header include `_AlgPolicy`, `_Compare`, `_BidirectionalIterator`, `_Sentinel`, `__prev_permutation`, `move`, `__comp`, `iter_swap`, `prev_permutation`.

## Control Flow

It scans from the end for a descending pivot, swaps with the rightmost smaller successor, reverses the suffix, or reverses the whole range when already minimal.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/iterator_operations.h`, `__algorithm/reverse.h` and support headers `__config`, `__iterator/iterator_traits.h`, `__utility/move.h`, `__utility/pair.h`, `__undef_macros`.

## Integration Points

It mirrors `next_permutation` and shares reverse/iterator-policy integration.

## Risks

Comparator handling with duplicates and suffix reversal determine exact lexicographic predecessor behavior.

## Test/Build Signals

Tests should cover empty/singleton ranges, normal predecessor, minimal reversal, duplicates, custom comparators, and returned boolean.
