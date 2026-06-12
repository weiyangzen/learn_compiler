# Research: sources/llvm-project/libcxxabi/test/catch_member_pointer_nullptr.pass.cpp

## Purpose

This test verifies that a thrown `nullptr` can be caught by pointer-to-data-member handlers, including const-qualified member pointer types.

## Important APIs and Data Structures

`struct A` contains `const int i` and `int j`. Typedefs `md1` and `md2` represent `const int A::*` and `int A::*`. The tests are compiled only when `__has_feature(cxx_nullptr)` is true; otherwise the test functions are empty.

## Control Flow

`test1` throws `nullptr` and expects `catch (md2 p)` to catch a null member pointer. `test2` throws `nullptr` and expects `catch (md1 p)` to catch. Alternate handlers assert false to validate ordering and matching.

## Dependencies

The file depends on exception support, `nullptr`, Clang-style `__has_feature`, and runtime support for matching `std::nullptr_t` exceptions against pointer-to-member handlers.

## Integration Points

It covers the ABI rule that a pointer or pointer-to-member handler matches `std::nullptr_t`. It complements ordinary pointer nullptr tests.

## Risks

Pointer-to-member null values are not necessarily represented like object null pointers, so matching must be type-driven rather than representation-driven. Missing nullptr feature detection can make the active test disappear on older language modes.

## Test and Build Signals

Lit disables the file for `no-exceptions`. In C++ modes with `nullptr`, a passing run catches both thrown null values in the intended member pointer handlers.
