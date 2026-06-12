# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.expected/assert.deref.pass.cpp

## Purpose
Checks hardening assertions for all `std::expected::operator*` overloads when no value is present.

## Important APIs/Data Structures
`std::expected`, `std::unexpect`, dereference overloads for `&`, `const&`, `&&`, `const&&`, `std::move`, `std::as_const`, and assertion helpers.

## Control Flow
An error-state `expected<int,int>` is dereferenced through each value category; every expression must assert that a value is required.

## Dependencies
Includes `<expected>`, `<utility>`, and `check_assertion.h`; requires C++23, unix headers, and hardening not set to none.

## Integration Points
Protects value access preconditions for `expected` dereference operators.

## Risks
Bound to libc++ hardening behavior and exact diagnostic string.

## Test/Build Signals
Passing means all dereference overloads reject error-state access under hardening.
