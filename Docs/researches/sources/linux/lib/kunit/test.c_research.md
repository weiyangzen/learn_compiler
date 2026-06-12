# Research: sources/linux/lib/kunit/test.c

## Purpose
This is the central KUnit runtime implementation: it manages test execution, TAP-style output, assertions, logging, parameters, cleanup, module notifications, and KUnit-managed allocations.

## Important APIs/Data Structures
- Global controls include `kunit_run_lock`, module parameters `enable`, `timeout`, and `stats_enabled`.
- `struct kunit_result_stats` tracks pass/skip/fail counts.
- Execution APIs include `kunit_run_tests()`, `__kunit_test_suites_init()`, `__kunit_test_suites_exit()`, `kunit_init_test()`, and `kunit_cleanup()`.
- Failure/logging helpers include `__kunit_fail_current_test_impl()`, `kunit_log_append()`, `__kunit_abort()`, and `__kunit_do_failed_assertion()`.
- Managed allocation helpers include `kunit_kmalloc_array()`, `kunit_kfree()`, `kunit_kfree_const()`, and `kunit_kstrdup_const()`.

## Control Flow
- Suite initialization sets status/log state, applies attributes and filters, then runs test cases under a global run mutex.
- Each case is wrapped in KUnit try/catch so assertions, faults, timeouts, and cleanup failures are converted into controlled test results.
- Parameterized tests iterate generated parameters and treat each parameter value as a subtest-like result while accumulating stats.
- Cleanup drains resources, logs warnings for leaked resources, destroys logs, and clears current-test state.
- Module notifiers initialize and exit KUnit suites when test modules load and unload.

## Dependencies
- Depends on KUnit public headers, local debugfs/device/hooks/string-stream/try-catch internals, Linux module parameters, mutexes, panic and scheduler helpers, memory-management headers, and module notifiers.
- Uses KUnit resource/action APIs implemented in `resource.c` and string streams implemented in `string-stream.c`.

## Integration Points
- This file is the integration hub for almost all KUnit suites in the kernel tree.
- Exports core symbols consumed by KUnit test modules and helper libraries.
- Connects boot/module lifecycle, debugfs reporting, and TAP output into one runtime path.

## Risks
- Timeout and fault handling rely on worker thread behavior from `try-catch.c`; changes can leave hung tests or misreported failures.
- Result accounting for skipped, failed, and parameterized cases must stay consistent with printed TAP output.
- Cleanup runs after failures and faults, so resource unwinding must tolerate partially initialized tests.
- Global current-test hooks can misattribute failures if concurrency assumptions change.

## Test/Build Signals
- Build signal: KUnit core module or built-in code links all exported symbols and module parameters.
- Runtime signal: KUnit self-tests pass and TAP/debugfs output reports correct suite/case counts, statuses, logs, and timing warnings.
