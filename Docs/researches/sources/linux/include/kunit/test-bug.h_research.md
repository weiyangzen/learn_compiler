# Research: sources/linux/include/kunit/test-bug.h

## Purpose
This header exposes narrow hooks that let non-test code notice or fail the currently running KUnit test. It supports assertions triggered from production code paths during a test.

## Important APIs/Data Structures
When KUnit is enabled, it declares the `kunit_running` static key and `kunit_hooks` table. The table supplies `fail_current_test()` and `get_static_stub_address()`. Public helpers are `kunit_get_current_test()` and `kunit_fail_current_test()`.

## Control Flow
`kunit_get_current_test()` first checks the static key and then returns `current->kunit_test`. `kunit_fail_current_test()` checks the same static branch and calls the hook with file and line metadata. When KUnit is not built, both helpers collapse to no-op or `NULL` behavior.

## Dependencies
The enabled path depends on jump labels/static keys and task state. The disabled path depends only on basic `NULL` definitions.

## Integration Points
Static stubs use this API to discover the active test. Production code can call `kunit_fail_current_test()` from instrumentation or bug handling paths.

## Risks
The active test is task-local; work running in another task will not automatically see the test unless KUnit has arranged that state. Hook calls assume KUnit initialized the function table when the static key is true.

## Test/Build Signals
Builds without KUnit should eliminate overhead. KUnit tests should verify failure reporting, no active-test returns, and static-stub lookup while a test is running.
