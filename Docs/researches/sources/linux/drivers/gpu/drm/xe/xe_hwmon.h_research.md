# Research: sources/linux/drivers/gpu/drm/xe/xe_hwmon.h

## Purpose
`xe_hwmon.h` exposes the Xe hwmon registration hook to the rest of the driver while hiding the implementation behind `CONFIG_HWMON` reachability.

## Important APIs/Data Structures
The header forward-declares `struct xe_device` and declares `int xe_hwmon_register(struct xe_device *xe)` when `CONFIG_HWMON` is reachable. If hwmon support is unavailable, it provides a static inline stub returning success.

## Control Flow
Callers can unconditionally invoke `xe_hwmon_register()`. The compile-time branch either links to the real implementation in `xe_hwmon.c` or uses the no-op inline version.

## Dependencies
The only direct include is `<linux/types.h>`. The header depends on the Kconfig symbol `CONFIG_HWMON` through `IS_REACHABLE()`.

## Integration Points
Device initialization code includes this header to register hwmon support without scattering hwmon Kconfig checks across the driver. The real implementation stores state in `xe->hwmon` and registers with the Linux hwmon core.

## Risks
The stub returns success, so callers cannot distinguish "hwmon disabled in build" from "registered successfully." This is intentional but means tests must account for configuration-dependent absence of sysfs hwmon entries.

## Test/Build Signals
A build with hwmon enabled should resolve the symbol from `xe_hwmon.c`; a build without reachable hwmon should compile through the inline stub. There are no runtime signals in the header itself.
