# Research: sources/linux/arch/sh/boards/mach-highlander/setup.c

## Purpose
This file is the main board-support description for `mach-highlander`. It turns arch/sh/boards/renesas/r7780rp/setup.c Renesas Solutions Highlander Support. Copyright (C) 2002 Atom Create Engineering Co., Ltd. Copyright (C) 2005 - 2008 Paul Mundt into concrete Linux devices, resources, clocks, GPIO wiring, machine-vector hooks, and power-management callbacks.

## Important APIs/data structures
Key functions include `ivdr_clk_enable`, `ivdr_clk_disable`, `r7780rp_power_off`, `highlander_irq_demux`. Important platform devices are `r8a66597_usb_host_device`, `m66592_usb_peripheral_device`, `cf_ide_device`, `heartbeat_device`, `ax88796_device`, `nor_flash_device`, `smbus_device`. Resource tables include `r8a66597_usb_host_resources`, `m66592_usb_peripheral_resources`, `cf_ide_resources`, `heartbeat_resources`, `ax88796_resources`, `nor_flash_resources`, `smbus_resources`. Machine-vector hooks are carried by `mv_highlander`. Notable kernel-facing APIs used here are `platform_add_devices`, `platform_device_register`, `device_initcall`, `pm_power_off`.

## Control flow
Control flow is front-loaded into early boot. Static tables are defined first, setup helpers adjust pins or clocks, and initcall or machine-vector hooks finally register devices, reserve memory, or install board callbacks once the relevant kernel stage is reached.

## Dependencies
Key header dependencies are `linux/init.h`, `linux/io.h`, `linux/platform_device.h`, `linux/ata_platform.h`, `linux/types.h`, `linux/mtd/physmap.h`, `linux/i2c.h`, `linux/irq.h`, .... It also depends on kernel services reached through `platform_add_devices`, `platform_device_register`, `device_initcall`, `pm_power_off`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `r7780rp_devices_setup`; device registration reaches `r8a66597_usb_host_device`, `m66592_usb_peripheral_device`, `cf_ide_device`, `heartbeat_device`, `ax88796_device`, `nor_flash_device`, `smbus_device`; machine-vector attachment uses `mv_highlander`; shutdown integration installs `pm_power_off`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Setup files also risk boot-order bugs because clocks, regulators, memory reservations, and platform devices are registered across several init stages.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `r7780rp_devices_setup`; expected devices should register, notably `r8a66597_usb_host_device`, `m66592_usb_peripheral_device`, `cf_ide_device`, `heartbeat_device`, `ax88796_device`, `nor_flash_device`, ...; power-off should follow the board callback rather than hanging.
