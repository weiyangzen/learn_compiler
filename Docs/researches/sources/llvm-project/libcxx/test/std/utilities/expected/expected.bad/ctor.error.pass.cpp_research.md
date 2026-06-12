# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.bad/ctor.error.pass.cpp

## Purpose

This test verifies the explicit `std::bad_expected_access<E>` constructor from an error object and confirms it stores the moved error.

## Important APIs/Data Structures

The target API is `explicit bad_expected_access(E e)`. The test uses `MoveOnly` to ensure move-only errors are supported and `std::convertible_to` to verify explicitness.

## Control Flow

Static assertions show `int` is not implicitly convertible to `std::bad_expected_access<int>`. `main` constructs `std::bad_expected_access<MoveOnly>` from `MoveOnly{3}` and asserts `error().get() == 3`.

## Dependencies

It includes `<cassert>`, `<concepts>`, `<expected>`, `<utility>`, `test_macros.h`, and `MoveOnly.h`. It is C++23-and-newer only.

## Integration Points

This file complements `error.member.pass.cpp`, which validates the accessors for the stored error. Together they cover storage and retrieval of `bad_expected_access<E>` payloads.

## Risks

An accidentally implicit constructor would alter overload resolution and exception construction. Failing to move the error would reject move-only error types or lose payload state.

## Test/Build Signals

Compile-time concept checks validate explicitness. Runtime assertion validates stored move-only error content.
