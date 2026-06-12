# Research: sources/linux/arch/sh/boards/mach-migor/setup.c

## Purpose
This file is the main board-support description for `mach-migor`. It turns Renesas System Solutions Asia Pte. Ltd - Migo-R Copyright (C) 2008 Magnus Damm into concrete Linux devices, resources, clocks, GPIO wiring, machine-vector hooks, and power-management callbacks.

## Important APIs/data structures
Key functions include `migor_nand_flash_cmd_ctl`, `migor_nand_flash_ready`, `migor_mode_pins`. Important platform devices are `smc91x_eth_device`, `sh_keysc_device`, `migor_nor_flash_device`, `migor_nand_flash_device`, `migor_lcdc_device`, `migor_ceu_device`, `sdhi_cn9_device`. Resource tables include `smc91x_eth_resources`, `sh_keysc_resources`, `migor_nor_flash_resources`, `migor_nand_flash_resources`, `migor_lcdc_resources`, `migor_ceu_resources`, `sdhi_cn9_resources`. Machine-vector hooks are carried by `mv_migor`. Notable kernel-facing APIs used here are `platform_add_devices`, `arch_initcall`, `sh_mobile_register_self_refresh`, `memblock_phys_alloc`.

## Control flow
Control flow is front-loaded into early boot. Static tables are defined first, setup helpers adjust pins or clocks, and initcall or machine-vector hooks finally register devices, reserve memory, or install board callbacks once the relevant kernel stage is reached.

## Dependencies
Key header dependencies are `linux/clkdev.h`, `linux/dma-map-ops.h`, `linux/init.h`, `linux/platform_data/tmio.h`, `linux/platform_device.h`, `linux/interrupt.h`, `linux/input.h`, `linux/input/sh_keysc.h`, .... It also depends on kernel services reached through `platform_add_devices`, `arch_initcall`, `sh_mobile_register_self_refresh`, `memblock_phys_alloc`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `migor_devices_setup`; device registration reaches `smc91x_eth_device`, `sh_keysc_device`, `migor_nor_flash_device`, `migor_nand_flash_device`, `migor_lcdc_device`, `migor_ceu_device`, `sdhi_cn9_device`; machine-vector attachment uses `mv_migor`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Setup files also risk boot-order bugs because clocks, regulators, memory reservations, and platform devices are registered across several init stages.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `migor_devices_setup`; expected devices should register, notably `smc91x_eth_device`, `sh_keysc_device`, `migor_nor_flash_device`, `migor_nand_flash_device`, `migor_lcdc_device`, `migor_ceu_device`, ....
