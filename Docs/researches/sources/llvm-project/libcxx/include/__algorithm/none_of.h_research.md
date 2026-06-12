# Research: sources/llvm-project/libcxx/include/__algorithm/none_of.h

## Purpose

`none_of.h` implements `std::none_of` as the negation of `any_of`.

## Important APIs/Data Structures

`none_of` delegates directly to `std::any_of(first,last,pred)` and negates the result. Visible declarations/signals in this header include `_InputIterator`, `_Predicate`, `none_of`, `__any_of`.

## Control Flow

The control flow is the `any_of` short-circuit scan, returning true only when no predicate invocation succeeds.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/any_of.h` and support headers `__config`, `__functional/identity.h`.

## Integration Points

It composes with predicate algorithms such as `is_partitioned`.

## Risks

Predicate side effects and short-circuit timing are inherited from `any_of`.

## Test/Build Signals

Tests should cover empty ranges, first/last true element, all false, stateful predicates, and constexpr availability.
