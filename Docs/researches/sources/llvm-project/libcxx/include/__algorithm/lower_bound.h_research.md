# Research: sources/llvm-project/libcxx/include/__algorithm/lower_bound.h

## Purpose

`lower_bound.h` implements lower-bound binary search and an internal one-sided search variant.

## Important APIs/Data Structures

`__lower_bound_bisecting`, `__lower_bound_onesided`, `__lower_bound`, and public `lower_bound` use comparator/projection invocation and `__half_positive`. Visible declarations/signals in this header include `_AlgPolicy`, `_Iter`, `_Type`, `_Proj`, `_Comp`, `_ForwardIterator`, `_Sent`, `_Tp`, `_Compare`, `__lower_bound_bisecting`, `__half_positive`, `__invoke`, `__lower_bound_onesided`, `__advance_to`, ....

## Control Flow

The normal path measures distance then bisects until the insertion point is found; the one-sided path exponentially advances to a candidate window before bisecting it.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/half_positive.h`, `__algorithm/iterator_operations.h` and support headers `__config`, `__functional/identity.h`, `__iterator/advance.h`, `__iterator/distance.h`, `__iterator/iterator_traits.h`, `__type_traits/invoke.h`, `__type_traits/is_callable.h`.

## Integration Points

It is a foundational sorted-range primitive used by binary search, equal-range style algorithms, and merge implementations.

## Risks

Input must be partitioned with respect to the value; bad comparators, expensive forward-iterator distance, and signed distance assumptions are the main risks.

## Test/Build Signals

Tests should cover found/not-found positions, first/last insertion points, duplicates, forward and random-access iterators, projections, and one-sided helper users.
