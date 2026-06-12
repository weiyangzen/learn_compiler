# Research: sources/llvm-project/libcxxabi/test/cxa_bad_typeid.pass.cpp

## Purpose

This test verifies that applying `typeid(*p)` to a null pointer to a polymorphic type throws `std::bad_typeid` when exceptions are enabled, or terminates through the configured handler otherwise.

## Important APIs and Data Structures

`Base` is polymorphic, `Derived` inherits from it, and `test_bad_typeid(Derived *p)` evaluates `typeid(*p).name()`. The test uses `std::bad_typeid`, terminate handler APIs, and `test_macros.h`.

## Control Flow

`main` installs `my_terminate`, calls `test_bad_typeid(nullptr)`, and expects an exception in normal exception-enabled builds. It catches `std::bad_typeid const&` and returns. If not caught, it restores the default terminate handler and terminates.

## Dependencies

The file requires RTTI, `<typeinfo>`, `<string>`, and C++11 or later by lit directive. Exception handling branches are conditional on `TEST_HAS_NO_EXCEPTIONS`.

## Integration Points

It exercises libcxxabi's `__cxa_bad_typeid` behavior and the standard exception type surfaced to user code.

## Risks

Incorrect null detection in `typeid` on polymorphic lvalues could dereference a null pointer or throw the wrong exception. No-exception builds must route to terminate consistently.

## Test and Build Signals

Lit excludes C++03. Passing under exceptions means `std::bad_typeid` is caught; passing without exceptions means the custom terminate handler exits successfully.
