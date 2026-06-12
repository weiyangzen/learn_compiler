# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.bad/base.compile.pass.cpp

## Purpose

This compile test verifies that `std::bad_expected_access<E>` derives from `std::bad_expected_access<void>`.

## Important APIs/Data Structures

The tested types are `std::bad_expected_access<void>`, `std::bad_expected_access<int>`, and `std::bad_expected_access<Foo>`. It uses `std::is_base_of_v`.

## Control Flow

There is no runtime control flow. Two `static_assert`s check inheritance for an arithmetic error type and a user-defined error type.

## Dependencies

It includes `<expected>` and `<type_traits>`. Lit disables modes before C++23.

## Integration Points

The inheritance relationship supports common exception handling for all `expected` error types. This file complements tests of constructors, `error()`, `what()`, and the void specialization.

## Risks

If specialization inheritance changes, catch-by-base behavior for `bad_expected_access<void>` can break. This is a type-only property that ordinary runtime expected tests might not notice.

## Test/Build Signals

Successful compilation is the signal. A failed inheritance relationship triggers a `static_assert`.
