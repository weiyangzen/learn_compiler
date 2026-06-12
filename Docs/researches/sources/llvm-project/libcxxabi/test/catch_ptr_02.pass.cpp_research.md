# Research: sources/llvm-project/libcxxabi/test/catch_ptr_02.pass.cpp

## Purpose

This test checks pointer catch ordering, cv qualification, null pointer adjustment, and base pointer adjustment for multiple and virtual inheritance.

## Important APIs and Data Structures

The file uses `struct A`, global `A a`, global `const A ca`, `base1`, `base2`, `derived : base1, base2`, and `vDerived : virtual public vBase`. It also uses `uintptr_t` to verify adjusted pointer arithmetic for a non-null derived pointer.

## Control Flow

Tests 1-4 verify `A*` and `const A*` handler ordering for mutable and const objects. Tests 5-7 throw `derived*` values and check null and non-null adjustment to `base2*`. Tests 8-10 exercise virtual base pointer catches for real objects, `nullptr`, and null `vDerived*`.

## Dependencies

The test depends on exceptions, pointer qualification conversion, multiple inheritance pointer adjustment, virtual base lookup, and C++11 `nullptr` for tests guarded by the `DISABLE_NULLPTR_TESTS` macro.

## Integration Points

It covers libcxxabi's pointer exception matching path for practical pointer adjustment cases, including the important distinction between null and non-null derived pointers.

## Risks

Non-null multiple-inheritance adjustment must add the correct base offset, while null pointers must remain null after conversion. Virtual base conversion needs RTTI-assisted adjustment and can differ across ABIs.

## Test and Build Signals

Lit disables it under `no-exceptions`. A passing run completes all ten tests; in pre-C++11 mode the explicit `nullptr` tests are skipped by macro.
