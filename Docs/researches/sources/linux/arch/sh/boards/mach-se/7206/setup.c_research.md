# Research: sources/linux/arch/sh/boards/mach-se/7206/setup.c

## Purpose
This file is the main board-support description for `mach-se`. It turns linux/arch/sh/boards/se/7206/setup.c Copyright (C) 2006  Yoshinori Sato Copyright (C) 2007 - 2008  Paul Mundt Hitachi 7206 SolutionEngine Support. into concrete Linux devices, resources, clocks, GPIO wiring, machine-vector hooks, and power-management callbacks.

## Important APIs/data structures
Key functions include `se7206_mode_pins`. Important platform devices are `smc91x_device`, `heartbeat_device`. Resource tables include `smc91x_resources`, `heartbeat_resource`. Machine-vector hooks are carried by `mv_se`. Notable kernel-facing APIs used here are `platform_add_devices`, `device_initcall`.

## Control flow
Control flow is front-loaded into early boot. Static tables are defined first, setup helpers adjust pins or clocks, and initcall or machine-vector hooks finally register devices, reserve memory, or install board callbacks once the relevant kernel stage is reached.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/platform_device.h`, `linux/smc91x.h`, `mach-se/mach/se7206.h`, `asm/io.h`, `asm/machvec.h`, `asm/heartbeat.h`. It also depends on kernel services reached through `platform_add_devices`, `device_initcall`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `se7206_devices_setup`; device registration reaches `smc91x_device`, `heartbeat_device`; machine-vector attachment uses `mv_se`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Setup files also risk boot-order bugs because clocks, regulators, memory reservations, and platform devices are registered across several init stages.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `se7206_devices_setup`; expected devices should register, notably `smc91x_device`, `heartbeat_device`.
