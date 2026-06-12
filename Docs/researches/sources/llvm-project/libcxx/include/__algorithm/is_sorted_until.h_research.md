# Research: sources/llvm-project/libcxx/include/__algorithm/is_sorted_until.h

## Purpose

`is_sorted_until.h` finds the first iterator that violates nondecreasing order under a comparator and projection.

## Important APIs/Data Structures

`__is_sorted_until` accepts iterator/sentinel/comparator/projection; public `is_sorted_until` validates comparator callability and uses identity projection. Visible declarations/signals in this header include `_Compare`, `_ForwardIterator`, `__is_sorted_until`, `__comp`, `is_sorted_until`.

## Control Flow

It compares each element with its predecessor and returns the current iterator when `current < previous` under the comparator.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h` and support headers `__config`.

## Integration Points

It provides the core implementation for `is_sorted` and ranges sortedness wrappers.

## Risks

The algorithm assumes a valid forward traversal and strict-weak-order comparator; projections must be safe to invoke repeatedly.

## Test/Build Signals

Tests should cover first violation, no violation, duplicates, projection-based ordering, custom comparators, and sentinel support.
