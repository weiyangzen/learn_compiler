# Research: sources/linux/arch/mips/sgi-ip22/ip22-gio.c

## Purpose
Implements the SGI GIO bus core, device registration, and slot enumeration logic. The implementation is organized around entry points like `gio_bus_release`, `gio_match_device`, `gio_dev_put`, `gio_release_dev`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `gio_bus_release`, `gio_match_device`, `gio_dev_put`, `gio_release_dev`, `gio_device_register`, `gio_device_unregister`, `gio_bus_match`, `gio_device_probe`. important local structures include `device`, `gio_device`, `attribute`, `resource`. exported symbols include `gio_dev_get`, `gio_dev_put`, `gio_release_dev`, `gio_device_register`, `gio_device_unregister`. notable register or flag macros include `HQ2_MYSTERY_OFFS`, `NEWPORT_USTATUS_OFFS`.

## Control Flow
Entry into the file is visible through init hooks such as `subsys_initcall(ip22_gio_init)`. Initialization creates platform-visible buses or devices, fills in resources or firmware properties, and leaves runtime ownership to the drivers bound against those objects.

## Dependencies
Direct dependencies include `linux/export.h`, `linux/kernel.h`, `linux/init.h`, `linux/slab.h`, `asm/addrspace.h`, `asm/paccess.h`, `asm/gio_device.h`, `asm/sgi/gio.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because Boot integration is explicit through `subsys_initcall(ip22_gio_init)`; cross-file linkage is provided by exported symbols `gio_dev_get`, `gio_dev_put`, `gio_release_dev`, `gio_device_register`, `gio_device_unregister`.

## Risks
Resource or enumeration errors can misdescribe hardware to generic drivers, leading to probe failures or incorrect runtime bindings. Exported symbols increase the blast radius because other files may depend on the exact semantics established here.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/export.h`, `linux/kernel.h`, `linux/init.h`, `linux/slab.h`, plus init-hook registration through `subsys_initcall(ip22_gio_init)`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
