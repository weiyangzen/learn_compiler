# Research: sources/linux/drivers/base/faux.c

## Purpose
`faux.c` implements a minimalist synthetic bus named `faux`. It is meant for devices that need driver-core lifetime, sysfs presence, and optional callbacks, but do not correspond to real hardware resources or need ordinary bus/driver matching logic.

## Important APIs/Data Structures
`struct faux_object` wraps `struct faux_device` plus `faux_device_ops` and attribute groups. The static `faux_bus_type` and singleton `faux_driver` provide the bus/driver pair. Exported APIs are `faux_device_create_with_groups()`, `faux_device_create()`, and `faux_device_destroy()`.

## Control Flow
`faux_bus_init()` allocates a root device, registers it, then registers the bus and its single synchronous driver. Device creation allocates a `faux_object`, initializes the embedded device, points it at either the caller's parent or the faux root, and calls `device_add()`. Binding always succeeds because `.match` returns true; `faux_probe()` then optionally calls caller-supplied `probe`, and only after success adds the requested sysfs groups. Destruction uses `device_del()` plus `put_device()` so the release callback frees the wrapper.

## Dependencies
The file depends on the generic driver core from `base.h`, `linux/device/faux.h` for the public API, and standard allocation/string helpers.

## Integration Points
Subsystems that want lightweight software-only devices can create them through `faux_device_create*()` and implement lifecycle behavior via `struct faux_device_ops`. The resulting devices participate in ordinary driver-core sysfs and reference counting, but not in real bus matching.

## Risks
Creation can synchronously invoke caller `probe` before `faux_device_create_with_groups()` returns, so callers must fully initialize backing state first. Because matching is unconditional and only one driver exists, any regression in faux-driver registration breaks the entire abstraction. Group addition occurs after probe success, which avoids exposing half-initialized attributes but means attribute visibility depends on callback success.

## Test/Build Signals
Initialization is explicit through `faux_bus_init()` from `driver_init()`. Runtime validation is straightforward: creation should yield a visible faux device under sysfs, optional probe/remove callbacks should run once per lifetime, and `faux_device_destroy()` should remove the device cleanly without leaks.
