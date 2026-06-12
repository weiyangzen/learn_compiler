# Research: sources/linux/include/linux/device/faux.h

## Purpose
`device/faux.h` declares a simple faux device abstraction for code that needs a `struct device` anchor without real bus resources or full platform-device binding logic.

## Important APIs/data structures
`struct faux_device` embeds `struct device`. `to_faux_device()` converts from embedded device to container. `struct faux_device_ops` provides optional `probe` and `remove` callbacks. APIs include `faux_device_create()`, `faux_device_create_with_groups()`, `faux_device_destroy()`, `faux_device_get_drvdata()`, and `faux_device_set_drvdata()`.

## Control flow
Code creates a faux device with a name, optional parent, optional ops, and optional sysfs groups. The internal faux bus/core path probes it, then users attach driver data or use it as a device parent for firmware, devres, logging, or sysfs. Destruction removes the device and invokes cleanup.

## Dependencies
It depends on container helpers and the full device model via `linux/device.h`.

## Integration points
It integrates lightweight pseudo-devices with driver-core services without allocating a `platform_device`. Intended uses include firmware downloads and basic tasks that need a device object but no hardware resources.

## Risks
It should not be used for devices with real resources or bus matching needs. Optional probe failure stops the create sequence. Lifetime follows device-core rules, so users must not access the embedded `dev` after destroy completes.

## Test/build signals
Build signal is users compiling against the faux device API. Runtime signals include create/probe, sysfs group exposure, driver data round trips, remove callback execution, and destroy cleanup.
