# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/sysfs.h

## Purpose
This header declares b43legacy sysfs lifecycle hooks.

## Important APIs/Data Structures
It forward-declares `struct b43legacy_wldev` and declares `b43legacy_sysfs_register(struct b43legacy_wldev *dev)` and `b43legacy_sysfs_unregister(struct b43legacy_wldev *dev)`.

## Control Flow
Callers register sysfs attributes after device initialization and unregister them during teardown. The implementation handles per-attribute creation and unwind internally.

## Dependencies
The header is intentionally minimal and only needs the forward declaration. Implementation dependencies are in `sysfs.c`.

## Integration Points
The b43legacy main lifecycle uses this header to expose administrative attributes for interference mitigation and short preamble control on the underlying device.

## Risks
The register/unregister calls must be balanced with the device lifetime. Calling unregister after the `struct device` has gone away, or registering before b43legacy reaches initialized state, would violate assumptions in `sysfs.c`.

## Test/Build Signals
Compile b43legacy lifecycle code against these declarations. Runtime validation should confirm sysfs files appear after initialization and disappear on device removal.
