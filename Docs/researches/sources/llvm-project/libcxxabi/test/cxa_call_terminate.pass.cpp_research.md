# Research: sources/llvm-project/libcxxabi/test/cxa_call_terminate.pass.cpp

## Purpose

This test verifies that an exception escaping a `noexcept` function calls terminate with the active exception still available through `std::current_exception`.

## Important APIs and Data Structures

`func()` is declared `TEST_NOEXCEPT` and throws `int` inside a try block whose only handler catches `float`. `terminate_handler` checks `std::current_exception() != nullptr` and exits.

## Control Flow

`main` installs `terminate_handler`, calls `func`, and expects the uncaught `int` in a noexcept function to trigger terminate. If `func` returns, `main` asserts false.

## Dependencies

The test requires exceptions, `TEST_NOEXCEPT` from `test_macros.h`, and correct `std::current_exception` behavior during termination.

## Integration Points

It covers libcxxabi's `__cxa_call_terminate` path and verifies that terminate runs while the thrown exception remains observable.

## Risks

Clearing the active exception too early would make `current_exception` null. Failing to enforce noexcept would let execution continue past `func`.

## Test and Build Signals

Lit disables it under `no-exceptions` and suppresses diagnosed exception warnings. Passing means the terminate handler observes a current exception and exits with status zero.
