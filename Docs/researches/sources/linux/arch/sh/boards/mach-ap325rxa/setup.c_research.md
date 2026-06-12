# Research: sources/linux/arch/sh/boards/mach-ap325rxa/setup.c

## Purpose
This file is the main board-support description for `mach-ap325rxa`. It turns Renesas - AP-325RXA (Compatible with Algo System ., LTD. - AP-320A) Copyright (C) 2008 Renesas Solutions Corp. Author : Yusuke Goda <goda.yuske@renesas.com> into concrete Linux devices, resources, clocks, GPIO wiring, machine-vector hooks, and power-management callbacks.

## Important APIs/data structures
Key functions include `ap320_wvga_set_brightness`, `ap320_wvga_power_on`, `ap320_wvga_power_off`, `ap325rxa_mode_pins`. Important platform devices are `smsc9118_device`, `ap325rxa_nor_flash_device`, `nand_flash_device`, `lcdc_device`, `ap325rxa_ceu_device`, `sdhi0_cn3_device`, `sdhi1_cn7_device`. Resource tables include `smsc9118_resources`, `ap325rxa_nor_flash_resources`, `nand_flash_resources`, `lcdc_resources`, `ceu_resources`, `sdhi0_cn3_resources`, `sdhi1_cn7_resources`. Machine-vector hooks are carried by `mv_ap325rxa`. Notable kernel-facing APIs used here are `platform_add_devices`, `arch_initcall`, `sh_mobile_register_self_refresh`, `memblock_phys_alloc`.

## Control flow
Control flow is front-loaded into early boot. Static tables are defined first, setup helpers adjust pins or clocks, and initcall or machine-vector hooks finally register devices, reserve memory, or install board callbacks once the relevant kernel stage is reached.

## Dependencies
Key header dependencies are `asm/clock.h`, `asm/io.h`, `asm/suspend.h`, `cpu/sh7723.h`, `linux/dma-map-ops.h`, `linux/clkdev.h`, `linux/delay.h`, `linux/device.h`, .... It also depends on kernel services reached through `platform_add_devices`, `arch_initcall`, `sh_mobile_register_self_refresh`, `memblock_phys_alloc`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `ap325rxa_devices_setup`; device registration reaches `smsc9118_device`, `ap325rxa_nor_flash_device`, `nand_flash_device`, `lcdc_device`, `ap325rxa_ceu_device`, `sdhi0_cn3_device`, `sdhi1_cn7_device`; machine-vector attachment uses `mv_ap325rxa`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Setup files also risk boot-order bugs because clocks, regulators, memory reservations, and platform devices are registered across several init stages.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `ap325rxa_devices_setup`; expected devices should register, notably `smsc9118_device`, `ap325rxa_nor_flash_device`, `nand_flash_device`, `lcdc_device`, `ap325rxa_ceu_device`, `sdhi0_cn3_device`, ....
