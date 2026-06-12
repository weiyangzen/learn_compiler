# Research: sources/linux/arch/sh/boards/board-urquell.c

## Purpose
This file is the main board-support description for `board-urquell.c`. It turns Renesas Technology Corp. SH7786 Urquell Support. Copyright (C) 2008  Kuninori Morimoto <morimoto.kuninori@renesas.com> Copyright (C) 2009, 2010  Paul Mundt Based on board-sh7785lcr.c into concrete Linux devices, resources, clocks, GPIO wiring, machine-vector hooks, and power-management callbacks.

## Important APIs/data structures
Key functions include `urquell_power_off`, `urquell_mode_pins`, `urquell_clk_init`. Important platform devices are `heartbeat_device`, `smc91x_eth_device`, `nor_flash_device`. Resource tables include `heartbeat_resource`, `smc91x_eth_resources`, `nor_flash_resources`. Machine-vector hooks are carried by `mv_urquell`. Notable kernel-facing APIs used here are `platform_add_devices`, `device_initcall`, `pm_power_off`.

## Control flow
Control flow is front-loaded into early boot. Static tables are defined first, setup helpers adjust pins or clocks, and initcall or machine-vector hooks finally register devices, reserve memory, or install board callbacks once the relevant kernel stage is reached.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/platform_device.h`, `linux/fb.h`, `linux/smc91x.h`, `linux/mtd/physmap.h`, `linux/delay.h`, `linux/gpio.h`, `linux/irq.h`, .... It also depends on kernel services reached through `platform_add_devices`, `device_initcall`, `pm_power_off`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `urquell_devices_setup`; device registration reaches `heartbeat_device`, `smc91x_eth_device`, `nor_flash_device`; machine-vector attachment uses `mv_urquell`; shutdown integration installs `pm_power_off`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Setup files also risk boot-order bugs because clocks, regulators, memory reservations, and platform devices are registered across several init stages.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `urquell_devices_setup`; expected devices should register, notably `heartbeat_device`, `smc91x_eth_device`, `nor_flash_device`; power-off should follow the board callback rather than hanging.
