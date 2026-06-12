# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_binary_search.h

## Purpose

`ranges_binary_search.h` implements `ranges::binary_search` over sorted forward ranges.

## Important APIs/Data Structures

`ranges::__binary_search` uses `std::__lower_bound<_RangeAlgPolicy>` and then checks comparator equivalence against the found element. Visible declarations/signals in this header include `__binary_search`, `_Type`, `_Proj`.

## Control Flow

Iterator and range overloads compute a lower bound, then return true when the iterator is not at end and `value` is not less than the projected element.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/iterator_operations.h`, `__algorithm/lower_bound.h` and support headers `__config`, `__functional/identity.h`, `__functional/invoke.h`, `__functional/ranges_operations.h`, `__iterator/concepts.h`, `__iterator/projected.h`, `__ranges/access.h`, `__ranges/concepts.h`, `__undef_macros`.

## Integration Points

It adapts lower-bound internals to ranges comparators and projections.

## Risks

The range must be sorted under the same comparator/projection; heterogeneous value comparison must satisfy the indirect strict weak order constraints.

## Test/Build Signals

Tests should cover found/not-found values, duplicates, projections, custom comparators, non-random-access forward ranges, and borrowed range behavior.
