# Research: sources/linux/drivers/sh/intc/userimask.c

## Purpose
Implements optional hardware-assisted userspace interrupt masking support for INTC controllers with a USERIMASK register page.

## Important APIs/Data Structures
Uses a single mapped `uimask` pointer, sysfs attribute `userimask`, init hook `userimask_sysdev_init`, and registration API `register_intc_userimask`.

## Control Flow
Platform code calls `register_intc_userimask` with a physical address; the function maps a 4 KiB page and logs supported levels. Late init obtains the root device for the `intc` bus and creates the `userimask` attribute. Reads return bits 7:4 from the mapped register. Writes parse a numeric level, reject values at or above the default INTC priority level, and write the unlock key plus level field.

## Dependencies
Depends on `CONFIG_INTC_USERIMASK`, INTC bus registration from `core.c`, MMIO mapping, sysfs device attributes, and default priority information.

## Integration Points
Exposes a sysfs control on the INTC subsystem root device. It is registered by platform code, not auto-discovered inside this file.

## Risks
Only one USERIMASK region can be registered; a second registration returns `-EBUSY`. The allowed level policy intentionally permits only levels below the default priority threshold. Wrong physical addresses expose incorrect MMIO to sysfs writes. The late init returns `-ENXIO` if no platform registered the feature.

## Test/Build Signals
Build with `CONFIG_INTC_USERIMASK`. Runtime tests should register a valid address, confirm sysfs attribute creation, read/write allowed levels, reject levels at or above the default priority, and reject duplicate registration.
