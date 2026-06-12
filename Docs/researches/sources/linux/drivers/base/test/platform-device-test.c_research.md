# Research: sources/linux/drivers/base/test/platform-device-test.c

## Purpose

This file contains KUnit tests for platform-device lifetime behavior in the device model. It focuses on whether device-managed (`devm_`) actions execute when platform devices are unregistered, both before and after probe, and whether device matching helpers behave correctly when given `NULL` firmware/device-tree handles.

## Important APIs/Data Structures

- `struct test_priv` stores probe/release completion flags, waitqueues, and a `struct device *` used by cleanup actions.
- `platform_device_devm_init()` allocates and initializes per-test state.
- Device-managed action callbacks are `devm_device_action()` and `devm_put_device_action()`.
- `fake_probe()` and `fake_driver` simulate a successfully probed platform driver.
- Two KUnit suites are defined:
  - `platform-device-devm`
  - `platform-device-match`

## Control Flow

- The first two tests allocate an unprobed `platform_device`, add it to the bus, register a `devm` action, unregister the device, then wait for the release action to fire.
- The next two tests first register `fake_driver`, create a matching platform device, wait for probe completion, add the `devm` action, unregister the device, and again wait for release completion. One variant also holds an extra `get_device()` reference to confirm `devm_put_device_action()` drops it correctly.
- `platform_device_find_by_null_test()` exercises lookup and match helpers with `NULL` OF/fwnode/ACPI inputs and asserts that they return `NULL` or `false` rather than dereferencing garbage or matching spuriously.

## Dependencies

- Uses KUnit infrastructure, `kunit/platform_device.h`, and `kunit/resource.h`.
- Depends on the platform bus, generic device model, OF/platform helpers, and bus-level match helpers.

## Integration Points

- Verifies behavior of generic device-managed resource cleanup against platform devices.
- Exercises platform-bus match helpers that are part of the generic driver core rather than a specific platform driver.
- The fake driver ensures the tests cover both unprobed and probed unregister paths.

## Risks

- These tests rely on short timeouts and asynchronous release signaling; on severely delayed environments they could fail even if logic is correct.
- The fake driver shares the static device name `"test"`, so accidental interactions with other test devices would be a risk if isolation assumptions changed.
- The tests validate high-level semantics, not all internal reference-count edges.

## Test/Build Signals

- Compiled when `CONFIG_DM_KUNIT_TEST` is enabled via the sibling Makefile.
- Success signals are KUnit pass results for release waitqueues and `NULL`-input matcher behavior.
- The presence of both devm and matcher suites gives coverage for lifetime cleanup and lookup edge cases in one file.
