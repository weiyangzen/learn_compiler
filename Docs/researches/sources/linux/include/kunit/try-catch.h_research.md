# Research: sources/linux/include/kunit/try-catch.h

## Purpose
This header defines KUnit's architecture-independent try/catch abstraction for running test code that may abort and then transferring control to cleanup/failure handling.

## Important APIs/Data Structures
`kunit_try_catch_func_t` is the callback type. `struct kunit_try_catch` stores the active test, result, try and catch callbacks, timeout, and caller context. Public functions are `kunit_try_catch_run()`, `kunit_try_catch_throw()`, and `kunit_try_catch_get_result()`.

## Control Flow
The runner invokes the try callback with supplied context. If code calls `kunit_try_catch_throw()`, execution is stopped at the throw site and the catch callback is entered. The result field records errno-style outcomes for the caller. KUnit assertions use this to abort a single test case without bringing down the kernel.

## Dependencies
The header only requires Linux types and a forward declaration of `struct kunit`; implementations depend on scheduler/thread or architecture support outside this file.

## Integration Points
`kunit/test.h` embeds a `struct kunit_try_catch` in each running `struct kunit`. Assertion and skip macros use it to halt a case.

## Risks
Throwing outside a properly initialized KUnit try/catch context would be invalid. Catch handlers must handle partially executed tests and release test-managed resources.

## Test/Build Signals
KUnit assertion tests should show that expectations continue while assertions abort. Timeout and errno propagation are the main runtime signals for the implementation behind this interface.
