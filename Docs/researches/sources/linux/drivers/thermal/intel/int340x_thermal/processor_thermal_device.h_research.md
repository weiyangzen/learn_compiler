# Research: sources/linux/drivers/thermal/intel/int340x_thermal/processor_thermal_device.h

## Purpose
This header is the shared contract for Intel processor thermal PCI drivers and their optional MMIO feature modules. It centralizes PCI device IDs, feature flags, shared state, and exported helper prototypes.

## Important APIs/Data Structures
`struct power_config` stores one PPCC power-limit entry. `struct proc_thermal_device` stores the device, ACPI companion, two power limits, INT340x zone, optional SoC DTS sensors, MMIO feature mask/base, and subdriver private data. `struct rapl_mmio_regs` describes RAPL MMIO register offsets. Feature flags such as `PROC_THERMAL_FEATURE_RAPL`, `FIVR`, `DVFS`, `WT_REQ`, `WT_HINT`, `POWER_FLOOR`, `PTC`, and `SOC_POWER_SLIDER` drive optional setup.

## Control Flow
The header itself has no runtime flow. PCI probes fill a `proc_thermal_device`, call `proc_thermal_mmio_add()` with the ID table feature mask, then call `proc_thermal_add()` for ACPI/thermal-zone exposure. Optional modules export add/remove and interrupt callbacks declared here.

## Dependencies
It depends on Intel RAPL types, PCI types, and local processor thermal users. Conditional inline stubs hide MMIO RAPL when `CONFIG_PROC_THERMAL_MMIO_RAPL` is disabled.

## Integration Points
All files in `int340x_thermal/processor_thermal_*` include this header. It is also the bridge to `intel_soc_dts_iosf` through the `soc_dts` pointer.

## Risks
Global feature flags are bitmasks, so accidental reuse or wrong ID table data can expose unsupported sysfs or MMIO accesses. Some function declarations are unconditional, requiring the matching objects to be linked when feature paths are compiled.

## Test/Build Signals
Build signals include successful compilation for both RAPL-enabled and RAPL-disabled configurations. Runtime validation is visible through PCI ID feature selection and correct creation/removal of the optional interfaces declared here.
