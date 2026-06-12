# Research: sources/linux/lib/kunit/kunit-test.c

## Purpose
This is the in-tree KUnit test coverage for core KUnit infrastructure: try/catch behavior, fault handling, managed resources and actions, logging, status updates, current-test tracking, test-managed devices, and static stubs.

## Important APIs/Data Structures
- `struct kunit_try_catch_test_context`, `struct kunit_test_resource_context`, and `struct driver_test_state` hold per-test state for different infrastructure areas.
- `kunit_try_catch_test_suite`, `kunit_fault_test_suite`, `kunit_resource_test_suite`, `kunit_log_test_suite`, `kunit_status_test_suite`, `kunit_device_test_suite`, `kunit_current_test_suite`, and `kunit_stub_test_suite` register the test groups.
- `fake_resource_*`, `increment_int`, `action_order_*`, and `driver_probe_hook`/`driver_remove_hook` are local fixtures that exercise cleanup, resource matching, and device-driver lifecycle.
- `KUNIT_DEFINE_ACTION_WRAPPER`, `KUNIT_EXPECT_*`, `KUNIT_ASSERT_*`, and `KUNIT_STATIC_STUB_REDIRECT` are the main KUnit mechanisms under test.

## Control Flow
- Each suite sets up fixture state, invokes one narrow KUnit API scenario, and checks resource lists, result status, log output, device refs, or stub redirection results.
- Try/catch cases initialize a `kunit_try_catch`, run either successful or throwing functions, and verify catch execution and result normalization.
- Resource tests allocate, remove, release, and clean up resources/actions, including ordering tests that assert LIFO cleanup semantics.
- Device and static-stub tests register temporary devices/drivers or replacement functions, then rely on KUnit cleanup to unwind them.

## Dependencies
- Includes KUnit public headers, `test-bug.h`, `static_stub.h`, KUnit device support, and local `string-stream.h`/`try-catch-impl.h`.
- Depends on Linux device model primitives and kernel allocation helpers used by the fixtures.

## Integration Points
- Runs as KUnit suites that validate exported helpers from `test.c`, `resource.c`, `try-catch.c`, `static_stub.c`, and device helpers.
- The tests are an integration surface for KUnit resource tracking because they inspect behavior that later KUnit users rely on implicitly.

## Risks
- Because this file tests infrastructure, false positives can hide regressions in many KUnit clients.
- Several tests depend on cleanup ordering and reference ownership; small changes in resource semantics can break device or action tests.
- Preprocessor branches around logging can make expectations differ across configuration options.

## Test/Build Signals
- Build signal: the KUnit test module compiles and links with KUnit core and device helpers.
- Runtime signal: the listed suites report expected pass/fail outcomes under a KUnit run, especially resource ordering and static stub activation/deactivation.
