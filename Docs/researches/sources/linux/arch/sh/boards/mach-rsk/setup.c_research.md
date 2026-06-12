# Research: sources/linux/arch/sh/boards/mach-rsk/setup.c

## Purpose
This file is the main board-support description for `mach-rsk`. It turns Renesas Technology Europe RSK+ Support. Copyright (C) 2008 Paul Mundt Copyright (C) 2008 Peter Griffin <pgriffin@mpc-data.co.uk> into concrete Linux devices, resources, clocks, GPIO wiring, machine-vector hooks, and power-management callbacks.

## Important APIs/data structures
Important platform devices are `flash_device`. Resource tables include `flash_resource`. Machine-vector hooks are carried by `mv_rsk`. Notable kernel-facing APIs used here are `platform_add_devices`, `device_initcall`.

## Control flow
Control flow is front-loaded into early boot. Static tables are defined first, setup helpers adjust pins or clocks, and initcall or machine-vector hooks finally register devices, reserve memory, or install board callbacks once the relevant kernel stage is reached.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/types.h`, `linux/platform_device.h`, `linux/interrupt.h`, `linux/mtd/mtd.h`, `linux/mtd/partitions.h`, `linux/mtd/physmap.h`, `linux/mtd/map.h`, .... It also depends on kernel services reached through `platform_add_devices`, `device_initcall`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `rsk_devices_setup`; device registration reaches `flash_device`; machine-vector attachment uses `mv_rsk`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Setup files also risk boot-order bugs because clocks, regulators, memory reservations, and platform devices are registered across several init stages.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `rsk_devices_setup`; expected devices should register, notably `flash_device`.
