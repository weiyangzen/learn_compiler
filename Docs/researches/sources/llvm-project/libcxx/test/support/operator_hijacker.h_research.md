# Research: sources/llvm-project/libcxx/test/support/operator_hijacker.h

## Purpose
Provides a trivially copyable type with deleted overloaded operators to test whether generic library code is vulnerable to ADL operator hijacking.

## Important APIs/Data Structures
`operator_hijacker` supports `<`, `==`, and function-call use, while deleting friend `operator&`, comma, logical-and, and logical-or templates. The file also specializes `std::hash<operator_hijacker>` and defines allocator and char-traits variants inheriting from it.

## Control Flow
There is no stateful runtime flow. The deleted friend operators participate in overload resolution when code performs unqualified or unsafe operations.

## Dependencies
Uses `<cstddef>`, `<functional>`, `<memory>`, `<string>`, `<type_traits>`, and `test_macros.h`.

## Integration Points
Container, allocator, string, and atomic tests use this type to require `std::addressof`, built-in logical control flow, and carefully qualified operations.

## Risks
The `std::hash` specialization is intentionally in namespace `std`; changes to hash requirements can affect this fixture.

## Test/Build Signals
Static assertions verify atomic-friendly trivial/copy/move properties. Compile failures expose ADL-sensitive implementation mistakes.
