# Research: sources/linux/arch/sh/boards/mach-ecovec24/setup.c

## Purpose
This file is the main board-support description for `mach-ecovec24`. It turns Copyright (C) 2009 Renesas Solutions Corp. Kuninori Morimoto <morimoto.kuninori@renesas.com> into concrete Linux devices, resources, clocks, GPIO wiring, machine-vector hooks, and power-management callbacks.

## Important APIs/data structures
Key functions include `usb0_port_power`, `usb1_port_power`, `usbhs_get_id`, `usbhs_phy_reset`, `ts_get_pendown_state`, `ts_init`, `mmc_spi_setpower`. Important platform devices are `heartbeat_device`, `nor_flash_device`, `sh_eth_device`, `usb0_host_device`, `usb1_common_device`, `usbhs_device`, `lcdc_device`, `ceu0_device`, .... Resource tables include `heartbeat_resource`, `nor_flash_resources`, `sh_eth_resources`, `usb0_host_resources`, `usb1_common_resources`, `usbhs_resources`, `lcdc_resources`, `ceu0_resources`, .... Machine-vector hooks are carried by `mv_ecovec`. Notable kernel-facing APIs used here are `platform_add_devices`, `platform_device_register`, `device_initcall`, `arch_initcall`, `sh_mobile_register_self_refresh`, `memblock_phys_alloc`.

## Control flow
Control flow is front-loaded into early boot. Static tables are defined first, setup helpers adjust pins or clocks, and initcall or machine-vector hooks finally register devices, reserve memory, or install board callbacks once the relevant kernel stage is reached.

## Dependencies
Key header dependencies are `asm/clock.h`, `asm/heartbeat.h`, `asm/suspend.h`, `cpu/sh7724.h`, `linux/delay.h`, `linux/device.h`, `linux/i2c.h`, `linux/io.h`, .... It also depends on kernel services reached through `platform_add_devices`, `platform_device_register`, `device_initcall`, `arch_initcall`, `sh_mobile_register_self_refresh`, `memblock_phys_alloc`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `arch_setup`, `devices_setup`; device registration reaches `heartbeat_device`, `nor_flash_device`, `sh_eth_device`, `usb0_host_device`, `usb1_common_device`, `usbhs_device`, `lcdc_device`, `ceu0_device`, ...; machine-vector attachment uses `mv_ecovec`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Setup files also risk boot-order bugs because clocks, regulators, memory reservations, and platform devices are registered across several init stages.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `arch_setup`, `devices_setup`; expected devices should register, notably `heartbeat_device`, `nor_flash_device`, `sh_eth_device`, `usb0_host_device`, `usb1_common_device`, `usbhs_device`, ....
