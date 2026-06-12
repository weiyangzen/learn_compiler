# Research: sources/linux/arch/sh/boards/mach-r2d/setup.c

## Purpose
This file is the main board-support description for `mach-r2d`. It turns Renesas Technology Sales RTS7751R2D Support. Copyright (C) 2002 - 2006 Atom Create Engineering Co., Ltd. Copyright (C) 2004 - 2007 Paul Mundt into concrete Linux devices, resources, clocks, GPIO wiring, machine-vector hooks, and power-management callbacks.

## Important APIs/data structures
Key functions include `r2d_chip_select`, `rts7751r2d_power_off`. Important platform devices are `cf_ide_device`, `spi_sh_sci_device`, `heartbeat_device`, `sm501_device`, `flash_device`. Resource tables include `cf_ide_resources`, `spi_sh_sci_resources`, `heartbeat_resources`, `sm501_resources`, `flash_resource`. Machine-vector hooks are carried by `mv_rts7751r2d`. Notable kernel-facing APIs used here are `platform_add_devices`, `platform_device_register`, `device_initcall`, `pm_power_off`.

## Control flow
Control flow is front-loaded into early boot. Static tables are defined first, setup helpers adjust pins or clocks, and initcall or machine-vector hooks finally register devices, reserve memory, or install board callbacks once the relevant kernel stage is reached.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/platform_device.h`, `linux/mtd/mtd.h`, `linux/mtd/partitions.h`, `linux/mtd/physmap.h`, `linux/ata_platform.h`, `linux/sm501.h`, `linux/sm501-regs.h`, .... It also depends on kernel services reached through `platform_add_devices`, `platform_device_register`, `device_initcall`, `pm_power_off`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `rts7751r2d_devices_setup`; device registration reaches `cf_ide_device`, `spi_sh_sci_device`, `heartbeat_device`, `sm501_device`, `flash_device`; machine-vector attachment uses `mv_rts7751r2d`; shutdown integration installs `pm_power_off`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Setup files also risk boot-order bugs because clocks, regulators, memory reservations, and platform devices are registered across several init stages.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `rts7751r2d_devices_setup`; expected devices should register, notably `cf_ide_device`, `spi_sh_sci_device`, `heartbeat_device`, `sm501_device`, `flash_device`; power-off should follow the board callback rather than hanging.
