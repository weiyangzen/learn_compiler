# Research: sources/llvm-project/libcxx/test/libcxx/utilities/expected/expected.expected/assert.error.pass.cpp

## Purpose
Checks hardening assertions for all `std::expected::error()` overloads when a value is present.

## Important APIs/Data Structures
`std::expected`, `std::in_place`, `error()` overloads for `&`, `const&`, `&&`, `const&&`, `std::move`, `std::as_const`, and assertion helpers.

## Control Flow
A value-state `expected<int,int>` calls `error()` through each value category; every call is expected to assert because there is no error object to access.

## Dependencies
Includes `<expected>`, `<utility>`, and `check_assertion.h`; requires C++23, unix headers, and enabled hardening.

## Integration Points
Complements value-access assertion tests by covering error-access preconditions.

## Risks
Specific to libc++ hardening mode and diagnostic text.

## Test/Build Signals
Passing means all error access overloads reject value-state access under hardening.
