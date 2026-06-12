# Research: sources/llvm-project/libcxx/include/__algorithm/is_permutation.h

## Purpose

`is_permutation.h` implements classic and C++14 `std::is_permutation` overloads, including iterator/sentinel internals and projection support.

## Important APIs/Data Structures

Key pieces are `_ConstTimeDistance`, `__is_permutation_impl`, multiple `__is_permutation` overloads, and public predicate/default overloads. Visible declarations/signals in this header include `_Iter1`, `_Sent1`, `_Iter2`, `_Sent2`, `_ConstTimeDistance`, `_AlgPolicy`, `_Proj1`, `_Proj2`, `_Pred`, `_ForwardIterator1`, `_Sentinel1`, `_ForwardIterator2`, `_BinaryPredicate`, `__is_permutation_impl`, ....

## Control Flow

It first skips a common equal prefix, optionally rejects unequal lengths, then for each not-yet-counted value counts occurrences in both remaining ranges.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h`, `__algorithm/iterator_operations.h` and support headers `__config`, `__functional/identity.h`, `__iterator/concepts.h`, `__iterator/distance.h`, `__iterator/iterator_traits.h`, `__type_traits/enable_if.h`, `__type_traits/invoke.h`, `__type_traits/is_callable.h`, `__type_traits/is_same.h`, `__utility/move.h`, ....

## Integration Points

Range algorithms can reuse the projection-aware internals, while classic public overloads enforce comparator callability.

## Risks

Worst-case complexity is quadratic; correctness relies on equivalence-like predicates and accurate distance handling for sentinel pairs.

## Test/Build Signals

Tests should cover equal prefixes, unequal lengths, duplicates, custom predicates/projections, random-access constant-distance paths, and C++14 two-range overloads.
