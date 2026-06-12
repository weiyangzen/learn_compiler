# Research: sources/llvm-project/libcxx/include/__algorithm/find_if_not.h

## Purpose

`find_if_not.h` implements projected `find_if_not` and the public `std::find_if_not` wrapper.

## Important APIs/Data Structures

`__find_if_not` delegates to `__find_if` with a generic lambda that negates `std::__invoke(pred, value)`; the public overload uses `__identity`. Visible declarations/signals in this header include `_Iter`, `_Sent`, `_Pred`, `_Proj`, `_ValT`, `_InputIterator`, `_Predicate`, `__find_if_not`, `__find_if`, `move`, `__invoke`, `find_if_not`, `__identity`.

## Control Flow

The function moves the iterator/sentinel into `__find_if`, evaluates projected values, and stops at the first element for which the predicate is false.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/find_if.h` and support headers `__config`, `__functional/identity.h`, `__type_traits/invoke.h`, `__utility/move.h`, `__undef_macros`.

## Integration Points

It reuses the `find_if` core so predicate/projection behavior remains aligned with the positive find algorithm.

## Risks

The lambda captures the predicate by reference; dangling or stateful predicates must outlive the delegated call. Macro push/pop protects names from platform macros.

## Test/Build Signals

Tests should cover all-true, first-false, empty ranges, move-only iterators where supported, projections, and constexpr configuration.
