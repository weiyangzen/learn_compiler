# Research: sources/llvm-project/libcxxabi/test/cxa_bad_cast.pass.cpp

## Purpose

This test verifies that a failed `dynamic_cast` to reference throws `std::bad_cast` when exceptions are enabled, and terminates through the configured handler when exceptions are unavailable.

## Important APIs and Data Structures

`Base` is polymorphic, `Derived` inherits from it, and global `Base gB` is not a `Derived`. `test_bad_cast` performs `dynamic_cast<Derived&>(b)`. The test uses `std::set_terminate`, `std::get_terminate`, and `std::bad_cast`.

## Control Flow

`main` installs `my_terminate`, then attempts the invalid reference dynamic_cast. With exceptions, it catches `std::bad_cast` and returns success. If no exception path succeeds, it restores the default terminate handler and calls `std::terminate`.

## Dependencies

The file requires RTTI and C++11 or later per lit's `UNSUPPORTED: c++03`. Exception-specific code is guarded by `TEST_HAS_NO_EXCEPTIONS` from `test_macros.h`.

## Integration Points

It exercises libcxxabi's dynamic cast failure path and construction/throwing of `std::bad_cast`, plus the standard terminate machinery for no-exception configurations.

## Risks

If dynamic_cast failure returns or throws the wrong exception type, the assertions or fallback terminate path expose it. Terminate handler changes must not leak beyond the test's failure path.

## Test and Build Signals

Lit excludes C++03. With exceptions, passing means catching `std::bad_cast const&`; without exceptions, passing means `my_terminate` exits with status zero.
