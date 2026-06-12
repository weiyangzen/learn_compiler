# Research: sources/linux/drivers/gpu/drm/xe/tests/xe_kunit_helpers.c

## Purpose
This file provides shared KUnit setup helpers for allocating fake Xe devices and preparing live Xe devices for tests.

## Important APIs/Data Structures
It exports `xe_kunit_helper_alloc_xe_device()`, `xe_kunit_helper_xe_device_test_init()`, and `xe_kunit_helper_xe_device_live_test_init()`. It also defines cleanup actions for restoring `test->priv` and releasing runtime PM references.

## Control Flow
Fake-device init allocates a parent device, allocates a DRM/Xe device, initializes fake PCI data, registers a restore action, and stores the Xe pointer in `test->priv`. Live-device init obtains the parameter Xe device, checks it is not wedged, gets runtime PM, registers a put action, and stores the pointer in `test->priv`.

## Dependencies
It depends on KUnit, KUnit static stubs/visibility, DRM KUnit helpers, Xe PCI fake-device initialization, Xe device types, and runtime PM.

## Integration Points
Many test suites use these functions as `kunit_suite.init` callbacks. The helpers bridge KUnit test state and Xe device setup.

## Risks
Incorrect `test->priv` restoration can leak or corrupt test-private state. Live-device setup assumes the device parameter is valid and runtime PM can be held for the test duration.

## Test/Build Signals
Exports are visible under `EXPORT_SYMBOL_IF_KUNIT`. Downstream suite initialization success is the primary signal.
