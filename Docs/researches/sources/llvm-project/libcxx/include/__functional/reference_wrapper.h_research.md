# Research: sources/llvm-project/libcxx/include/__functional/reference_wrapper.h

## Purpose
This header implements `std::reference_wrapper`, `ref`, `cref`, and related common-reference and comparison support.

## Important APIs/Data Structures
`reference_wrapper<T>` stores a `T*`, exposes `type`, implicit conversion to `T&`, `get`, and an invoking call operator. Helper factories `ref` and `cref` create wrappers and delete rvalue overloads. C++20 adds common-reference support; C++26 adds equality and three-way comparison friends.

## Control Flow
Construction accepts only bindable lvalues by using overload resolution against a deleted rvalue helper, then stores `addressof` the referenced object. Invocation forwards to `std::__invoke(get(), args...)`. Comparison operators, when enabled, compare or synthesize comparison from the referenced objects.

## Dependencies
It depends on synthesized comparison, convertibility concepts, weak result type, address utilities, common-reference traits, desugaring traits, invoke traits, const/same/specialization traits, and forwarding utilities.

## Integration Points
`bind.h` unwraps `reference_wrapper` through `__mu`; `identity.h` recognizes wrappers around identity projections; comparator desugaring passes through wrapped operations. Ranges common-reference machinery integrates wrapper types into concept checks.

## Risks
Dangling prevention depends on deleting rvalue `ref`/`cref` and construction constraints. Invocation and comparisons must preserve reference semantics. Common-reference partial specializations are concept-sensitive and can affect ranges algorithms broadly.

## Test/Build Signals
Tests should cover construction from lvalues only, `ref`/`cref`, invocation, member invocation, common_reference behavior, C++26 comparisons, desugaring pass-through, constexpr/noexcept behavior, and interaction with `bind`.
