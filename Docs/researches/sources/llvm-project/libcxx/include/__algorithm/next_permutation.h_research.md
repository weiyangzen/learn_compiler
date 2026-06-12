# Research: sources/llvm-project/libcxx/include/__algorithm/next_permutation.h

## Purpose

`next_permutation.h` implements `std::next_permutation`, transforming a bidirectional range to the next lexicographic ordering.

## Important APIs/Data Structures

`__next_permutation` returns `__next_permutation_result<iterator>`; public overloads expose the boolean flag. Visible declarations/signals in this header include `_AlgPolicy`, `_Compare`, `_BidirectionalIterator`, `_Sentinel`, `__next_permutation`, `move`, `__comp`, `iter_swap`, `next_permutation`.

## Control Flow

It scans from the end for a pivot where `*i < *i+1`, swaps with the rightmost greater successor, reverses the suffix, or reverses the whole range when already maximal.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/iterator_operations.h`, `__algorithm/reverse.h` and support headers `__config`, `__iterator/iterator_traits.h`, `__utility/move.h`, `__utility/pair.h`, `__undef_macros`.

## Integration Points

It is paired with `prev_permutation` and uses policy iterator operations plus `reverse`.

## Risks

Comparator strictness and correct suffix reversal determine lexicographic behavior, especially with duplicates.

## Test/Build Signals

Tests should cover empty/singleton ranges, normal advance, maximal reversal, duplicates, custom comparators, and returned boolean.
