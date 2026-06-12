# Research: sources/llvm-project/libcxx/include/__algorithm/includes.h

## Purpose

`includes.h` implements `std::includes`, testing whether every sorted element in the second range appears in the first sorted range.

## Important APIs/Data Structures

`__includes` accepts iterator/sentinel pairs, comparator, and projections; public overloads wrap comparators with `__comp_ref_type` or use `__less<>`. Visible declarations/signals in this header include `_Iter1`, `_Sent1`, `_Iter2`, `_Sent2`, `_Comp`, `_Proj1`, `_Proj2`, `_InputIterator1`, `_InputIterator2`, `_Compare`, `__includes`, `__invoke`, `includes`, `move`, ....

## Control Flow

It advances through the second range, moving the first range forward until each needed element is matched or a missing/out-of-order condition is found.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/comp_ref_type.h` and support headers `__config`, `__functional/identity.h`, `__type_traits/invoke.h`, `__type_traits/is_callable.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

This sorted-range primitive is used by classic algorithms and can be reused by ranges wrappers through projection-aware internals.

## Risks

Both input ranges must be sorted under the comparator; duplicates and asymmetric comparators are the main semantic hazards.

## Test/Build Signals

Tests should cover empty second range, empty first range, duplicate counts, custom comparators, projections, and compile-time callable checks.
