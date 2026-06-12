# Research: sources/llvm-project/libcxx/include/__algorithm/find_if.h

## Purpose

`find_if.h` implements projected `find_if` support and the public `std::find_if` overload.

## Important APIs/Data Structures

`__find_if(_Iter,_Sent,_Pred,_Proj)` uses `std::__invoke` on the projection and predicate; `find_if` supplies `__identity`. Visible declarations/signals in this header include `_Iter`, `_Sent`, `_Pred`, `_Proj`, `_InputIterator`, `_Predicate`, `__find_if`, `__assume_valid_range`, `__invoke`, `find_if`, `__identity`.

## Control Flow

After `__assume_valid_range`, it linearly advances until `pred(proj(*it))` is true or the sentinel is reached.

## Dependencies

Direct dependencies are support headers `__config`, `__functional/identity.h`, `__memory/valid_range.h`, `__type_traits/invoke.h`.

## Integration Points

This is a shared primitive for negated find variants and C++20 ranges algorithms that need iterator/sentinel plus projection support.

## Risks

Predicate or projection side effects occur in strict left-to-right iterator order; invalid ranges are treated as an optimizer assumption.

## Test/Build Signals

Tests should check iterator/sentinel behavior, projection forwarding, constexpr execution, and that the returned iterator is `last` when no element matches.
