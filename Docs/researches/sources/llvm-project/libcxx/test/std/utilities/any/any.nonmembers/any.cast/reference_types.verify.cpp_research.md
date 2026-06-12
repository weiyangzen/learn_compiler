# Research: sources/llvm-project/libcxx/test/std/utilities/any/any.nonmembers/any.cast/reference_types.verify.cpp

## Purpose
This compile-time test verifies that pointer overloads of `std::any_cast` reject reference `ValueType` parameters. Pointer casts should be requested with the object type, not `T&`, `T&&`, or const reference variants.

## Important APIs/Data Structures
The APIs are `any_cast<T>(any*) noexcept` and `any_cast<T>(any const*) noexcept`. The file uses a `std::any` containing an `int`, a const reference to it, and expected static assertion diagnostics stating that `_ValueType` may not be a reference.

## Control Flow
The `test` function performs invalid pointer casts against both mutable and const `std::any` pointers. Each invalid reference-qualified request is annotated with an expected error and note.

## Dependencies
The file includes `<any>` only. It depends on Clang verify support and libc++ diagnostic wording.

## Integration Points
This file complements runtime pointer cast tests by enforcing the template constraints that keep pointer `any_cast` type matching simple and non-reference based.

## Risks
The exact internal diagnostic text includes `_ValueType`, so implementation refactors that rename internals may require test updates even if behavior is unchanged.

## Test/Build Signals
The file is a C++17-and-newer `.verify.cpp`. Passing means the compiler emits the expected static assertion for every invalid reference type request.
