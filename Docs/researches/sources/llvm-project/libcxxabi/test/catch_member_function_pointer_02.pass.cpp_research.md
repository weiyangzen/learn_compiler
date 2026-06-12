# Research: sources/llvm-project/libcxxabi/test/catch_member_function_pointer_02.pass.cpp

## Purpose

This test verifies exception matching for `noexcept` pointers to member functions. It checks that a noexcept member function pointer can match a non-noexcept handler where allowed, while a non-noexcept pointer cannot match a noexcept handler.

## Important APIs and Data Structures

`struct X` has a templated member function `f<Noexcept>() noexcept(Noexcept)`. `FnType<Noexcept>` aliases the corresponding pointer-to-member function type.

## Control Flow

`main` runs four `check` instantiations covering all throw/catch noexcept combinations. The typed handler asserts the expected conversion truth table: it catches when `ThrowNoexcept || !CatchNoexcept`; otherwise catch-all handles it. `check_deep` throws the address of a noexcept PMF variable and requires the exact `FnType<true>*` handler.

## Dependencies

The test requires C++17 noexcept function types, exceptions, and PMF typeinfo that records noexcept. It is expected to fail on GCC 14 and 15 per the file's lit directives.

## Integration Points

It exercises libcxxabi's member function pointer catch matching and noexcept conversion support, complementing the free-function pointer noexcept test.

## Risks

Dropping noexcept at the wrong indirection level can make `check_deep` catch incorrectly. Implementations that do not model noexcept function types in PMF RTTI will fail the conversion matrix.

## Test and Build Signals

Lit excludes C++03, C++11, C++14, and `no-exceptions`, and marks selected GCC versions XFAIL. Passing means all four matrix cases and the nested pointer case follow the asserted behavior.
