# Research: sources/linux/drivers/base/test/root-device-test.c

## Purpose

This file provides KUnit coverage for `devm` cleanup behavior on root devices, meaning devices not attached to a normal bus. It mirrors the platform-device tests but exercises the bus-less root-device path.

## Important APIs/Data Structures

- `struct test_priv` stores release state, a waitqueue, and the root `struct device *`.
- `root_device_devm_init()` allocates and initializes per-test state.
- `devm_device_action()` and `devm_put_device_action()` are the cleanup callbacks under test.
- Test cases:
  - `root_device_devm_register_unregister_test`
  - `root_device_devm_register_get_unregister_with_devm_test`

## Control Flow

- Each test registers a root device with `root_device_register()`, adds a `devm` action, unregisters the device, and waits for the release callback to set `release_done`.
- The second test takes an extra device reference before registering the action and uses `devm_put_device_action()` to confirm cleanup still completes when outstanding references exist.
- The KUnit suite `root-device-devm` packages both cases.

## Dependencies

- Uses KUnit resource helpers and the generic device model’s root-device helpers.
- Depends on `devm_add_action_or_reset()`, waitqueues, and reference-count semantics in the driver core.

## Integration Points

- Complements `platform-device-test.c` by validating the same cleanup contract on a bus-less device path.
- Provides regression coverage for root-device users that rely on `devm` actions executing at unregister time.

## Risks

- As with the platform tests, short timeout-based waiting could be sensitive to unusual scheduler latency.
- Because root devices bypass a normal bus/probe lifecycle, these tests cover a narrower but important lifetime path; changes to root-device internals could regress behavior without affecting bus-backed devices.

## Test/Build Signals

- Built under `CONFIG_DM_KUNIT_TEST`.
- Pass/fail is driven by whether the release waitqueue is signaled after `root_device_unregister()`.
- Together with `platform-device-test.c`, this file gives paired coverage across bus-backed and root-device unregister cleanup.
