# Research: sources/llvm-project/libcxx/include/__algorithm/find_first_of.h

## Purpose

`find_first_of.h` implements `std::find_first_of`, returning the first element in the first range that is equal to any element in the second range.

## Important APIs/Data Structures

`__find_first_of_ce` and the predicate-taking/default `find_first_of` overloads; the default overload uses `__equal_to`. Visible declarations/signals in this header include `_ForwardIterator1`, `_ForwardIterator2`, `_BinaryPredicate`, `__find_first_of_ce`, `__pred`, `find_first_of`, `__equal_to`.

## Control Flow

The helper performs a nested scan: for each iterator in `[first1,last1)`, it walks `[first2,last2)` and returns as soon as the predicate succeeds, otherwise it returns `last1`.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/comp.h` and support headers `__config`.

## Integration Points

It is the classic algorithm entry point and the base behavior that range wrappers and callers expect for predicate-based subsequence membership.

## Risks

The quadratic search is intentional but sensitive to expensive predicates; correctness depends on both input ranges remaining valid through nested iteration.

## Test/Build Signals

Compile signals are constexpr availability and overload resolution; tests should cover empty ranges, first/last matches, custom predicates, and no-match returns.
