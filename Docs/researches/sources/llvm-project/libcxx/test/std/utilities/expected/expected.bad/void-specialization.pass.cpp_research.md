# Research: sources/llvm-project/libcxx/test/std/utilities/expected/expected.bad/void-specialization.pass.cpp

## Purpose

This test validates the `std::bad_expected_access<void>` specialization, including its protected special members, inheritance from `std::exception`, and public `what()`.

## Important APIs/Data Structures

It defines `struct Inherit : std::bad_expected_access<void>` to access protected constructors and assignments. Tested operations include default construction, copy/move construction, copy/move assignment, destructor availability, and `what()`.

## Control Flow

`main` performs static inheritance checks, then constructs and assigns `Inherit` objects in scoped blocks. It verifies each operation is `noexcept` with `ASSERT_NOEXCEPT` and checks `what()` returns non-null.

## Dependencies

It includes `<cassert>`, `<exception>`, `<expected>`, `<type_traits>`, `<utility>`, and `test_macros.h`. It is C++23-and-newer only.

## Integration Points

`bad_expected_access<void>` is the common base for typed `bad_expected_access<E>`. This test supports the inheritance guarantee checked by `base.compile.pass.cpp`.

## Risks

Publicly exposing constructors would violate the standard shape; making them unusable by derived classes would break typed exceptions. `what()` must remain non-throwing and non-null.

## Test/Build Signals

Successful runtime execution and static assertions validate the specialization. `ASSERT_NOEXCEPT` catches exception-specification regressions.
