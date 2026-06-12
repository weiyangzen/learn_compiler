# Research: sources/linux/drivers/base/power/runtime-test.c

## Purpose
This file contains KUnit tests for generic runtime PM behavior on synthetic devices. It validates reference counting, disabled-state semantics, idle handling, error recovery, and a common probe-time activation sequence.

## Important APIs/Data Structures
- Test cases:
  `pm_runtime_depth_test()`, `pm_runtime_already_suspended_test()`, `pm_runtime_idle_test()`, `pm_runtime_disabled_test()`, `pm_runtime_error_test()`, `pm_runtime_probe_active_test()`.
- Uses `kunit_device_register()` to create synthetic devices and public runtime PM APIs from `<linux/pm_runtime.h>`.
- Registers a KUnit suite named `pm_runtime_test_cases`.

## Control Flow
- `pm_runtime_depth_test()` checks usage-count depth, transition from suspended to active, and nested get/put behavior.
- `pm_runtime_already_suspended_test()` explores the return codes of suspend/autosuspend helpers when the device is already suspended.
- `pm_runtime_idle_test()` verifies idle behavior before and after dropping the active reference.
- `pm_runtime_disabled_test()` confirms that a never-enabled device is treated as active-but-disabled and that most runtime PM entry points fail with `-EACCES` while still affecting internal references.
- `pm_runtime_error_test()` injects a fake runtime-resume error via `dev->power.runtime_error`, verifies the resulting `-EINVAL` surfaces, clears the error with `pm_runtime_set_suspended()`, and then rechecks normal behavior.
- `pm_runtime_probe_active_test()` models a probe path that marks the device active before enabling runtime PM, then shows the device suspends when first idled.

## Dependencies
- KUnit core and KUnit device helper.
- Public runtime PM APIs and direct access to selected `dev->power` fields for fault injection.
- Standard errno semantics from the PM runtime core.

## Integration Points
- Built only when `CONFIG_PM_RUNTIME_KUNIT_TEST` is enabled by the local PM makefile.
- Exercises runtime PM semantics that the broader driver core, including system PM code in `main.c`, relies on.
- The tests double as executable documentation for surprising return-code conventions like `1` meaning “already active” or “already suspended”.

## Risks
- These tests cover generic runtime PM semantics, not subsystem-specific wrappers or drivers with custom runtime callbacks.
- Direct fault injection into `dev->power.runtime_error` is useful but tightly coupled to internal runtime PM behavior.
- Because synthetic devices have minimal hardware context, integration issues with wake IRQs, PM domains, or clocks are out of scope.

## Test/Build Signals
- The suite should run and pass when `CONFIG_PM_RUNTIME_KUNIT_TEST=y`.
- High-value assertions include:
  disabled-state `-EACCES` behavior, clearing of `runtime_error`, and the probe-time `pm_runtime_set_active()` sequence.
