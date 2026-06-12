# Research: sources/llvm-project/libcxx/test/support/callable_types.h

## Purpose
Provides callable objects with distinct copy, move, const, noexcept, assignment, member-function, and value-category behavior for testing invocation wrappers such as `function`, `bind`, `invoke`, `not_fn`, and ranges call paths.

## Important APIs/data structures
`returns_true` is a simple constexpr function. `MoveOnlyCallable`, `CopyCallable`, `ConstCallable`, and `NoExceptCallable` expose templated call operators with controlled special members and return values. `CopyAssignableWrapper` and `MoveAssignableWrapper` test assignability constraints. `MemFunCallable` supplies const and non-const member functions. `CallType` encodes constness and value category. `ForwardingCallObject::State` records the last call type and argument type-id using `type_id.h`.

## Control flow
Callable constructors copy or move their stored value; move constructors flip the source value to expose moves. `ForwardingCallObject` overloads `operator()` for `&`, `const&`, `&&`, and `const&&`, records the call once, and `State::check_call` validates and clears the record.

## Dependencies
Depends on `test_macros.h`, `type_id.h`, and assertions made available through those test headers.

## Integration points
Used by tests that need to verify perfect forwarding, preservation of call qualifiers, noexcept propagation, and wrapper handling of move-only or non-const callables.

## Risks
`ForwardingCallObject::State` asserts if more than one call is recorded before checking. Tests must use `check_call` after each invocation.

## Test/build signals
Failures appear as assertions for wrong forwarding, static failures for unsupported special-member requirements, or incorrect returned boolean values after copy or move paths.
