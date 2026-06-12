# Research: sources/llvm-project/libcxx/include/__algorithm/is_sorted.h

## Purpose

`is_sorted.h` implements `std::is_sorted` by checking whether no sortedness violation appears before `last`.

## Important APIs/Data Structures

`is_sorted` delegates to `std::__is_sorted_until` with comparator wrapping or default `__less<>`. Visible declarations/signals in this header include `_ForwardIterator`, `_Compare`, `is_sorted`.

## Control Flow

The helper returns true when the first unsorted iterator equals the end iterator.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h`, `__algorithm/is_sorted_until.h` and support headers `__config`.

## Integration Points

It is the boolean companion to `is_sorted_until` and shares that implementation's projection/comparator behavior.

## Risks

Comparator strictness and iterator category requirements are inherited; adjacent equivalent elements must remain accepted.

## Test/Build Signals

Tests should cover empty/singleton ranges, sorted/equal/unsorted ranges, custom comparators, and constexpr execution.
