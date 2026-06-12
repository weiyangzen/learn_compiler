# Research: sources/llvm-project/libcxx/include/__algorithm/merge.h

## Purpose

`merge.h` implements stable merge of two sorted input ranges into an output iterator.

## Important APIs/Data Structures

`__merge` performs the core merge loop; public `merge` wraps the comparator or uses `__less<>`. Visible declarations/signals in this header include `_Compare`, `_InputIterator1`, `_InputIterator2`, `_OutputIterator`, `__merge`, `__comp`, `merge`.

## Control Flow

It repeatedly chooses from the second range only when `second < first`, otherwise from the first range, then copies any remaining suffix.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/copy.h` and support headers `__config`.

## Integration Points

It is the out-of-place counterpart to `inplace_merge` and a building block for sorted-range composition.

## Risks

Inputs must be sorted; overlapping output with inputs outside standard allowances and comparator violations are main risks.

## Test/Build Signals

Tests should cover empty sides, duplicates for stability, custom comparators, output iterator categories, and move/copy behavior.
