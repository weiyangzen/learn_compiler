# Research: sources/llvm-project/libcxx/include/__algorithm/min_element.h

## Purpose

`min_element.h` implements projection-aware internals and public `std::min_element`.

## Important APIs/Data Structures

`__min_element` accepts comparator and projection; public overloads validate callable comparators and use identity projection. Visible declarations/signals in this header include `_Comp`, `_Iter`, `_Sent`, `_Proj`, `_ForwardIterator`, `_Compare`, `__min_element`, `__invoke`, `__identity`, `move`, `min_element`.

## Control Flow

It returns `last` for an empty range, otherwise scans once and updates the saved iterator when the current element is less than the saved minimum.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h` and support headers `__config`, `__functional/identity.h`, `__iterator/iterator_traits.h`, `__type_traits/invoke.h`, `__type_traits/is_callable.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

It is used by `min` and ranges minimum wrappers.

## Risks

Tie handling keeps the first minimum; projections and comparators must be safe to invoke repeatedly.

## Test/Build Signals

Tests should cover empty ranges, projection-based minima, ties, custom comparators, and constexpr mode.
