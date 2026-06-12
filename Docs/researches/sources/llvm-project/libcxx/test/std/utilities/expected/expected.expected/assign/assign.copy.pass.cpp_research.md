# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.expected/assign/assign.copy.pass.cpp

## Purpose

This test validates copy assignment for `std::expected<T,E>`, covering all combinations of source and destination value/error state, constraints, reinitialization strategy, invalid writes, and exception safety.

## Important APIs/Data Structures

The target API is `constexpr expected& operator=(const expected& rhs)`. Local fixtures `NotCopyConstructible`, `NotCopyAssignable`, and `MoveMayThrow` check deletion rules. Traced, noexcept, throwing, and invalid-write helper types are imported from `../../types.h`.

## Control Flow

Static assertions verify copy assignment is enabled only when `T` and `E` are copy constructible/assignable and at least one move construction path is nothrow. `test()` covers value/value assignment, value/error reinitialization, error/value reinitialization, error/error assignment, returned reference identity, trace flag expectations, and invalid-write guards. `testException()` verifies rollback when copying the new value or error throws.

## Dependencies

It includes `<cassert>`, `<concepts>`, `<expected>`, `<type_traits>`, `<utility>`, `../../types.h`, and `test_macros.h`. It is C++23-and-newer only.

## Integration Points

This file is a core assignment conformance test for `expected<T,E>`. It complements value assignment, move assignment, unexpected assignment, and emplace tests in the same suite.

## Risks

Copy assignment must update `has_value()` only after successful reinitialization. Exception rollback is subtle because the implementation may temporarily move the old object depending on noexcept properties. Constraint mistakes can expose deleted or unsafe operations.

## Test/Build Signals

Compile-time assertions catch overload availability regressions. Runtime and constexpr assertions validate state transitions, trace behavior, and rollback under exceptions.
