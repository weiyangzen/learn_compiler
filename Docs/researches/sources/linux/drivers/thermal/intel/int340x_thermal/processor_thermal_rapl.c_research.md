# Research: sources/linux/drivers/thermal/intel/int340x_thermal/processor_thermal_rapl.c

## Purpose
This file exposes processor thermal MMIO RAPL registers through the generic Intel RAPL/powercap framework. It creates an `intel-rapl-mmio` control type and package domain for package 0.

## Important APIs/Data Structures
`rapl_mmio_priv` is the global `struct rapl_if_priv`. `rpi_mmio[]` defines primitive masks, shifts, register IDs, and units for limits, energy, locks, time windows, performance status, and policy. `rapl_mmio_default` maps package and DRAM domain register offsets under the processor thermal MMIO base.

## Control Flow
`proc_thermal_rapl_add()` populates `rapl_mmio_priv` register MMIO pointers from `proc_priv->mmio_base`, sets RAPL interface callbacks, registers a powercap control type, checks for an existing package domain, and adds package 0. `proc_thermal_rapl_remove()` finds and removes package 0 and unregisters the control type.

## Dependencies
The module depends on `CONFIG_PROC_THERMAL_MMIO_RAPL`, Intel RAPL internal APIs, powercap registration, and processor thermal MMIO mapping.

## Integration Points
It is invoked by `proc_thermal_mmio_add()` when `PROC_THERMAL_FEATURE_RAPL` is set. User space sees the result through the powercap `intel-rapl-mmio` hierarchy rather than through processor thermal sysfs groups.

## Risks
State is global and package registration is hard-coded for package 0. MMIO read/write primitives require non-null mapped registers, and unsupported registers return `-EINVAL`. Existing package domain conflicts abort setup.

## Test/Build Signals
Build signals include successful import of `INTEL_RAPL`. Runtime signals include a powercap control type named `intel-rapl-mmio`, package and DRAM domains with expected constraints, and clean removal on driver unload.
