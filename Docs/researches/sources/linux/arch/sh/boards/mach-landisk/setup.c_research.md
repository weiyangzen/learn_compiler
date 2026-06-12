# Research: sources/linux/arch/sh/boards/mach-landisk/setup.c

## Purpose
This file is the main board-support description for `mach-landisk`. It turns arch/sh/boards/landisk/setup.c I-O DATA Device, Inc. LANDISK Support. Copyright (C) 2000 Kazumoto Kojima Copyright (C) 2002 Paul Mundt into concrete Linux devices, resources, clocks, GPIO wiring, machine-vector hooks, and power-management callbacks.

## Important APIs/data structures
Key functions include `landisk_power_off`. Important platform devices are `cf_ide_device`, `rtc_device`. Resource tables include `cf_ide_resources`. Machine-vector hooks are carried by `mv_landisk`. Notable kernel-facing APIs used here are `platform_add_devices`, `device_initcall`, `pm_power_off`, `__set_io_port_base`.

## Control flow
Control flow is front-loaded into early boot. Static tables are defined first, setup helpers adjust pins or clocks, and initcall or machine-vector hooks finally register devices, reserve memory, or install board callbacks once the relevant kernel stage is reached.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/platform_device.h`, `linux/ata_platform.h`, `linux/pm.h`, `linux/mm.h`, `asm/machvec.h`, `mach-landisk/mach/iodata_landisk.h`, `asm/io.h`. It also depends on kernel services reached through `platform_add_devices`, `device_initcall`, `pm_power_off`, `__set_io_port_base`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `landisk_devices_setup`; device registration reaches `cf_ide_device`, `rtc_device`; machine-vector attachment uses `mv_landisk`; shutdown integration installs `pm_power_off`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Setup files also risk boot-order bugs because clocks, regulators, memory reservations, and platform devices are registered across several init stages.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `landisk_devices_setup`; expected devices should register, notably `cf_ide_device`, `rtc_device`; power-off should follow the board callback rather than hanging.
