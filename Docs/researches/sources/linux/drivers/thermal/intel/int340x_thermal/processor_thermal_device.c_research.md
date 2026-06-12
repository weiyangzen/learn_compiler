# Research: sources/linux/drivers/thermal/intel/int340x_thermal/processor_thermal_device.c

## Purpose
This file provides the shared processor thermal reporting implementation used by processor thermal PCI drivers. It creates the legacy ACPI thermal zone, exposes PPCC power-limit data, exposes TCC offset control, and coordinates optional MMIO feature modules.

## Important APIs/Data Structures
The central structure is `struct proc_thermal_device` from the companion header. Exported APIs include `proc_thermal_add()`, `proc_thermal_remove()`, suspend/resume helpers, and `proc_thermal_mmio_add()/remove()`. Sysfs surfaces include `tcc_offset_degree_celsius` and the `power_limits` group. It uses ACPI `PPCC`, `_TMP`, notify event `0x83`, Intel TCC helpers, and INT340x zone helpers.

## Control Flow
`proc_thermal_add()` stores device/ACPI pointers, reads `PPCC`, selects `_TMP` or a TCC-based temperature callback, registers an INT340x zone, installs ACPI notification, and creates sysfs files. `proc_thermal_notify()` refreshes PPCC and notifies thermal core about power capability changes. Suspend saves TCC offset and optional SoC slider state; resume refreshes PPCC, restores TCC offset, and resumes the slider. `proc_thermal_mmio_add()` maps BAR0 when any feature is set and conditionally adds RAPL, PTC, RFIM, workload request/hint, and SoC slider modules with rollback labels.

## Dependencies
The file depends on ACPI, PCI MMIO mapping, Intel TCC, INT340x thermal zones, and optional processor thermal submodules.

## Integration Points
Legacy and newer PCI drivers allocate `proc_thermal_device` and call these helpers. Optional feature flags from PCI IDs determine which submodule sysfs/debugfs/powercap/platform-profile interfaces appear.

## Risks
Rollback paths call some removal helpers even when the matching feature may not have been created. Power-floor sysfs visibility depends on MMIO feature flags being set before group creation. TCC offset persistence uses a single static value.

## Test/Build Signals
Build validates namespace imports for `INTEL_TCC` and `INT340X_THERMAL`. Runtime signals include `power_limits` attributes populated from `PPCC`, a processor thermal zone, working TCC offset reads/writes, and successful optional feature setup based on PCI feature masks.
