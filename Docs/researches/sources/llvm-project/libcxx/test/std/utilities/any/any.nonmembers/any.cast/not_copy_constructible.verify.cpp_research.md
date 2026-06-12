# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.nonmembers/any.cast/not_copy_constructible.verify.cpp

## Purpose
This compile-time test verifies `std::any_cast` constraints for non-copy-constructible and non-movable requested value types. It ensures by-value casts from lvalue or const lvalue `any` reject non-copyable types, while rvalue casts reject types that cannot be moved when required.

## Important APIs/Data Structures
The APIs are the reference and value overloads of `std::any_cast`. The file defines `no_copy` with deleted copy construction and `no_move` with deleted move construction. `expected-error-re` annotations check static assertion messages in `<any>`.

## Control Flow
`test` creates an empty `std::any` and instantiates several casts. Invalid lvalue and const-lvalue by-value casts of `no_copy` are expected to fail. An rvalue cast of `no_copy` is accepted because the type is movable. An rvalue cast of `no_move` is expected to fail.

## Dependencies
The file includes `<any>` and uses an additional Clang verify flag to ignore unexpected follow-on errors after the intended static assertions.

## Integration Points
This test protects the `any_cast` template constraints that prevent extraction forms requiring unavailable copy or move operations.

## Risks
The test is compile-time only and does not validate runtime storage behavior for similar types. Diagnostic matching remains tied to libc++ wording.

## Test/Build Signals
As a `.verify.cpp` test, success means compilation fails exactly where annotated. The file is unsupported before C++17.
