# Research: sources/linux/lib/kunit/platform.c

## Purpose
This file implements KUnit-managed wrappers for platform devices and drivers so tests can allocate, register, wait for probe, and unregister platform-bus objects without manual cleanup code.

## Important APIs/Data Structures
- `kunit_platform_device_alloc()` allocates a managed `struct platform_device` through a KUnit resource.
- `kunit_platform_device_add()` registers a device and converts cleanup from `platform_device_put()` to `platform_device_unregister()` when appropriate.
- `struct kunit_platform_device_probe_nb` and `kunit_platform_device_prepare_wait_for_probe()` use a bus notifier and completion to wait for driver binding.
- `kunit_platform_driver_register()` registers a platform driver and adds an unregister action.

## Control Flow
- Allocation creates a resource whose init calls `platform_device_alloc()` and whose free calls `platform_device_put()`.
- Adding a device calls `platform_device_add()` first; if the device came from KUnit allocation, the resource free callback is switched to unregister to preserve refcount ownership.
- Probe waiting checks `device_is_bound()` under the device lock, completes immediately if already bound, otherwise registers a `BUS_NOTIFY_BOUND_DRIVER` notifier and test cleanup action.
- Driver registration calls `platform_driver_register()` and records `platform_driver_unregister()` as an action that runs when the test exits.

## Dependencies
- Depends on Linux completions, platform bus/device/driver APIs, KUnit resource/action APIs, and `kunit/platform_device.h` declarations.
- Uses `platform_bus_type` notifier registration and device locking from the driver core.

## Integration Points
- Provides exported GPL helpers used by KUnit tests for platform drivers and by `platform-test.c`.
- Integrates KUnit resource lifetime with platform-device reference transfer rules, making it a bridge between KUnit and the generic driver model.

## Risks
- Incorrect conversion between put and unregister cleanup can underflow or leak platform device references.
- Notifier registration is ordered around `device_lock()`; races in bound-state checks could miss completions if changed carelessly.
- Callers must not use a managed device after test cleanup unregisters it.

## Test/Build Signals
- Build signal: exports resolve for KUnit users including `platform-test.c`.
- Runtime signal: platform KUnit tests pass and no reference-count warnings appear during cleanup.
