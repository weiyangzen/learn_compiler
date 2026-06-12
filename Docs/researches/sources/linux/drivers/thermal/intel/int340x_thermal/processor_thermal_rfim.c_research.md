# Research: sources/linux/drivers/thermal/intel/int340x_thermal/processor_thermal_rfim.c

## Purpose
This processor thermal submodule exposes radio-frequency interference mitigation controls for FIVR, DVFS, and DLVR hardware blocks. It maps named sysfs attributes to MMIO bitfields and a small number of mailbox-backed values.

## Important APIs/Data Structures
`struct mmio_reg` describes read-only state, offset, bit width, mask, and shift. String arrays define attribute names for FIVR, DVFS, and DLVR. Mapping tables convert selected DLVR numeric values into user-facing strings on some devices. Exported APIs are `proc_thermal_rfim_add()` and `proc_thermal_rfim_remove()`.

## Control Flow
Generic RFIM show/store macros resolve the attribute name, choose the correct register table, read or update the MMIO bitfield, and optionally map strings to/from integers. `proc_thermal_rfim_add()` creates the `fivr`, `dlvr`, and/or `dvfs` sysfs groups based on feature flags and selects DLVR tables by PCI device ID. The DVFS group also includes mailbox-backed `rfi_restriction` and `ddr_data_rate`, with NVL using PCI config space for DDR data rate.

## Dependencies
The module depends on processor thermal MMIO mapping, sysfs, PCI IDs from `processor_thermal_device.h`, and mailbox helpers for selected DVFS attributes.

## Integration Points
`proc_thermal_mmio_add()` invokes this file when any of `PROC_THERMAL_FEATURE_FIVR`, `DVFS`, or `DLVR` are set. The resulting sysfs groups are attached to the processor thermal PCI device.

## Risks
Some selected register tables and mapping pointers are global, so multiple devices could interfere. The store macro masks the target register field but does not explicitly reject values larger than the field mask. Error rollback in group creation only removes subsets based on feature combinations.

## Test/Build Signals
Runtime validation includes correct group creation per feature flag, read-only attributes rejecting writes, mapped DLVR values showing strings on LNL/PTL/WCL devices, and mailbox-backed RFIM attributes returning valid data.
