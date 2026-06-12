# Research: sources/linux/lib/kunit/device.c

## Purpose
This file implements KUnit-managed fake devices and drivers on a dedicated `kunit` bus. It lets tests create device-model objects whose lifecycle is automatically tied to the test context.

## Important APIs and Data Structures
- `kunit_bus_init()` and `kunit_bus_shutdown()` manage the root device and bus type.
- `kunit_driver_create()` registers a KUnit-managed `struct device_driver`.
- `kunit_device_register_with_driver()` creates a fake device for a supplied driver.
- `kunit_device_register()` creates both a matching driver and device.
- `kunit_device_unregister()` releases a managed device early.
- `struct kunit_device` wraps `struct device`, owner `struct kunit`, and optional managed driver pointer.

## Control Flow
Bus init registers a root device named `kunit`, then registers a bus type. Driver creation allocates a driver from the KUnit test context, registers it, and adds a cleanup action. Device registration allocates a `struct kunit_device`, sets name, release callback, bus, parent, registers the device, initializes DMA masks, and adds a cleanup action. Early unregister releases cleanup actions and frees managed driver name storage when applicable.

## Dependencies
The file depends on Linux device and DMA mapping APIs, KUnit test/resource helpers, and the internal `device-impl.h` declarations.

## Integration Points
KUnit tests that need device-model objects call the exported device helpers. Cleanup is integrated with `kunit_add_action()` and `kunit_release_action()` so devices/drivers are unregistered at test teardown or early when requested.

## Risks
`kunit_device_register_with_driver()` currently creates a device on the KUnit bus but does not attach the supplied driver through matching logic in this file; callers must understand the driver model behavior they need. The root bus device must be initialized before tests create devices. Early unregister must match the managed object created or cleanup actions may be left inconsistent.

## Test/Build Signals
Build inclusion comes through `kunit-objs`. Runtime signals include successful root bus registration, driver/device registration return values, and automatic cleanup at KUnit test teardown.
