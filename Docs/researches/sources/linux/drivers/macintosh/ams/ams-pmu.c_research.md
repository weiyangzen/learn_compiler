# Research: sources/linux/drivers/macintosh/ams/ams-pmu.c

## Purpose
This file implements the PMU/ADB transport backend for late PowerBook Apple Motion Sensor hardware.

## Important APIs/Data Structures
It defines PMU register numbers for XYZ axes, vendor, freefall, shock, and control registers. `ams_pmu_cmd` stores the PMU command byte discovered from device tree. Backend callbacks include `ams_pmu_get_xyz()`, `ams_pmu_get_vendor()`, `ams_pmu_clear_irq()`, and `ams_pmu_exit()`.

## Control Flow
`ams_pmu_init()` fills common `ams_info` callbacks, reads the PMU command from the `reg` property, disables and clears interrupts, calls `ams_sensor_attach()`, writes default freefall/shock/control thresholds, clears pending interrupts, marks the device present, and enables interrupts. Register reads/writes are synchronous PMU requests wrapped around completions. Exit detaches common state, disables/clears interrupts, clears `has_device`, and logs unload.

## Dependencies
It depends on PMU request APIs, ADB request/completion structures, device-tree properties, AMS common core attach/detach, and task-context synchronous register access.

## Integration Points
`ams-core.c` calls `ams_pmu_init()` when it finds a compatible `sms` OF node and the PMU variant is built. The common core uses PMU callbacks for raw axis reads, vendor checks, and interrupt clearing.

## Risks
The synchronous PMU helpers use static `struct adb_request` objects and must only be called from task context, as noted in the source. A missing or malformed `reg` property prevents probing. PMU request failures return silent default values in reads and writes, reducing runtime error visibility.

## Test/Build Signals
Build requires `CONFIG_SENSORS_AMS_PMU`. Runtime signals include PMU-based AMS detection log, readable axes through common sysfs/input paths, successful freefall/shock interrupt clearing, and clean interrupt disable on module exit.
