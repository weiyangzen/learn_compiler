# Research: sources/linux/drivers/thermal/intel/int340x_thermal/platform_temperature_control.c

## Purpose
This processor thermal submodule exposes Platform Temperature Control (PTC) MMIO registers through sysfs and debugfs. It supports three PTC instances and lets user space configure target temperature, enable state, and thermal tolerance.

## Important APIs/Data Structures
`struct ptc_data` describes one PTC instance: MMIO offset, PCI device, dynamic attribute group, per-attribute device attributes, and group name. `ptc_mmio_regs[]` describes bit width, mask, shift, and units for each register field. Exported APIs are `proc_thermal_ptc_add()` and `proc_thermal_ptc_remove()`.

## Control Flow
`proc_thermal_ptc_add()` initializes three static instances at offsets `0x5B20`, `0x5B28`, and `0x5B30`, creates sysfs groups `ptc_0_control` through `ptc_2_control`, and creates debugfs override files. Show paths read the 64-bit PTC register, extract the named field, and apply units. Store paths parse decimal input, scale fields with 0.5C units, validate masks, and do read-modify-write under `ptc_lock`. Debugfs temperature writes program override value and enable bits, clearing override when zero is written.

## Dependencies
The module depends on a processor thermal PCI device with a mapped `proc_priv->mmio_base`, sysfs, debugfs, and `processor_thermal_device.h`.

## Integration Points
It is enabled by `PROC_THERMAL_FEATURE_PTC` via `proc_thermal_mmio_add()`. User space interacts with PTC sysfs groups under the PCI device and optional debugfs files under `platform_temperature_control`.

## Risks
`ptc_create_groups()` return values are ignored in `proc_thermal_ptc_add()`, so partial sysfs setup may be hidden. Static global instance data assumes one active device. Debugfs override is writable and directly changes thermal input behavior.

## Test/Build Signals
Build requires debugfs and processor thermal exports. Runtime validation includes sysfs groups for all three instances, correct 0.5C scaling, input rejection above masks, and cleanup of groups/debugfs on remove.
