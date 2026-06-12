# Research: sources/linux/lib/kunit/platform-test.c

## Purpose
This file tests the KUnit platform-device and platform-driver helper API, confirming that test-managed allocation, registration, cleanup, and probe-completion support work with the Linux platform bus.

## Important APIs/Data Structures
- `kunit_platform_device_alloc_test`, `kunit_platform_device_add_test`, `kunit_platform_device_add_twice_fails_test`, and `kunit_platform_device_add_cleans_up` cover managed platform devices.
- `struct kunit_platform_driver_test_context` embeds a `platform_driver` with test data for probe verification.
- `kunit_platform_driver_probe`, `kunit_platform_driver_register_test`, and `kunit_platform_device_prepare_wait_for_probe_completes_when_already_probed` exercise driver registration and probe notification.
- `kunit_platform_device_suite` and `kunit_platform_driver_suite` publish the test cases.

## Control Flow
- Device tests allocate a `platform_device`, add it to the bus, and verify cleanup by searching for device names after test cleanup.
- The add-twice case ensures duplicate registration fails rather than corrupting ownership.
- Driver tests register a driver, wait for a probe completion or handle already-bound devices, and verify probe state stored through container data.

## Dependencies
- Includes `<linux/platform_device.h>`, `<kunit/platform_device.h>`, and `<kunit/test.h>`.
- Depends on platform bus registration, device iteration, completions, and KUnit assertions.

## Integration Points
- Directly validates `platform.c` helpers that KUnit driver tests use to create synthetic platform devices and drivers.
- Touches the platform bus, so failures can reveal both KUnit helper bugs and device-model assumption changes.

## Risks
- Tests that search device state after cleanup can become flaky if names or ids collide with unrelated platform devices.
- Probe waiting depends on notifier ordering and completion timing.
- Reference ownership bugs may manifest as leaks or underflows only after test cleanup.

## Test/Build Signals
- Build signal: KUnit platform-device test module compiles with platform bus support.
- Runtime signal: KUnit reports success for device allocation/add/cleanup and driver probe-wait scenarios.
