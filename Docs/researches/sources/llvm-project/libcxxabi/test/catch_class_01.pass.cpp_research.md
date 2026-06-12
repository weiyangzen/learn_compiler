# Research: sources/llvm-project/libcxxabi/test/catch_class_01.pass.cpp

## Purpose

This test validates basic class exception lifetime and rethrow behavior. It ensures an object thrown by value can be caught by value, rethrown as the original exception, then caught by const reference without losing state.

## Important APIs and Data Structures

`struct A` has a static `count`, an `id_` field, copy constructor, and destructor. The count tracks live original/copy exception objects across throw, catch-by-value, rethrow, and final catch.

## Control Flow

`f1` throws `A(3)`. `f2` catches by value as `A a`, checks that an `A` object is live and that `id_` is preserved, then uses bare `throw;`. `main` catches the rethrown exception as `const A&`, checks the id again, and finally asserts `A::count == 0`.

## Dependencies

The test depends on C++ exception object allocation, copy construction into catch-by-value parameters, destructor cleanup, and correct bare rethrow semantics. It uses `<exception>`, `<stdlib.h>`, and `<assert.h>`.

## Integration Points

It covers libcxxabi's class exception matching, catch parameter object construction, active exception tracking, and cleanup after the last handler exits.

## Risks

Mismanaging catch-by-value copies can leave the count wrong. Incorrect rethrow implementation could throw the catch parameter copy instead of the original object or lose the active exception.

## Test and Build Signals

The file is unsupported without exceptions. Passing requires all id and count assertions to hold and final destruction to restore `A::count` to zero.
