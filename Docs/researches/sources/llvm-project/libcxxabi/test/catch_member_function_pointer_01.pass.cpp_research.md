# Research: sources/llvm-project/libcxxabi/test/catch_member_function_pointer_01.pass.cpp

## Purpose

This test checks exception handler matching for pointers to member functions. It ensures const-qualified and non-const member function pointer types are distinct and that derived/base member function pointer catches and `void*` catches are not incorrectly accepted.

## Important APIs and Data Structures

`struct A` defines `foo()` and `bar() const`; `struct B : public A` provides a derived class for member pointer tests. Typedefs `mf1`, `mf2`, `dmf1`, and `dmf2` describe non-const and const member function pointer types on `A` and `B`.

## Control Flow

`test1` throws `&A::foo` and requires `mf1`, not `mf2`. `test2` throws `&A::bar` and requires `mf2`, not `mf1`. `test_derived` throws null member function pointers for base and derived types, confirming no cross-class catch conversions. `test_void` confirms member function pointers cannot be caught as `void*`.

## Dependencies

The test depends on exception support, pointer-to-member-function typeinfo, and compiler support for the template convertibility checks. It is `XFAIL: gcc` for a known GCC bug with const PMF catches.

## Integration Points

It constrains libcxxabi's handler matching for member function pointers, which must not reuse ordinary object pointer conversion rules.

## Risks

PMF representations and type encodings are ABI-specific. A runtime that ignores cv qualification on the member function type or allows class conversions for PMFs would produce false matches.

## Test and Build Signals

Lit disables the test without exceptions and expects GCC failure. Passing means `test1`, `test2`, `test_derived`, and `test_void` complete with only the exact intended handlers firing.
