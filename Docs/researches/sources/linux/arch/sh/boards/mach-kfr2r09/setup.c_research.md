# Research: sources/linux/arch/sh/boards/mach-kfr2r09/setup.c

## Purpose
This file is the main board-support description for `mach-kfr2r09`. It turns KFR2R09 board support code Copyright (C) 2009 Magnus Damm into concrete Linux devices, resources, clocks, GPIO wiring, machine-vector hooks, and power-management callbacks.

## Important APIs/data structures
Key functions include `kfr2r09_usb0_gadget_i2c_setup`, `kfr2r09_serial_i2c_setup`, `kfr2r09_usb0_gadget_i2c_setup`, `kfr2r09_serial_i2c_setup`, `kfr2r09_usb0_gadget_setup`, `kfr2r09_mode_pins`. Important platform devices are `kfr2r09_nor_flash_device`, `kfr2r09_nand_flash_device`, `kfr2r09_sh_keysc_device`, `kfr2r09_sh_lcdc_device`, `kfr2r09_usb0_gadget_device`, `kfr2r09_ceu_device`, `kfr2r09_sh_sdhi0_device`. Resource tables include `kfr2r09_nor_flash_resources`, `kfr2r09_nand_flash_resources`, `kfr2r09_sh_keysc_resources`, `kfr2r09_sh_lcdc_resources`, `kfr2r09_usb0_gadget_resources`, `kfr2r09_ceu_resources`, `kfr2r09_sh_sdhi0_resources`. Machine-vector hooks are carried by `mv_kfr2r09`. Notable kernel-facing APIs used here are `platform_add_devices`, `platform_device_register`, `device_initcall`, `sh_mobile_register_self_refresh`, `memblock_phys_alloc`.

## Control flow
Control flow is front-loaded into early boot. Static tables are defined first, setup helpers adjust pins or clocks, and initcall or machine-vector hooks finally register devices, reserve memory, or install board callbacks once the relevant kernel stage is reached.

## Dependencies
Key header dependencies are `asm/clock.h`, `asm/io.h`, `asm/machvec.h`, `asm/suspend.h`, `cpu/sh7724.h`, `linux/clkdev.h`, `linux/delay.h`, `linux/gpio.h`, .... It also depends on kernel services reached through `platform_add_devices`, `platform_device_register`, `device_initcall`, `sh_mobile_register_self_refresh`, `memblock_phys_alloc`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `kfr2r09_devices_setup`; device registration reaches `kfr2r09_nor_flash_device`, `kfr2r09_nand_flash_device`, `kfr2r09_sh_keysc_device`, `kfr2r09_sh_lcdc_device`, `kfr2r09_usb0_gadget_device`, `kfr2r09_ceu_device`, `kfr2r09_sh_sdhi0_device`; machine-vector attachment uses `mv_kfr2r09`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Setup files also risk boot-order bugs because clocks, regulators, memory reservations, and platform devices are registered across several init stages.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `kfr2r09_devices_setup`; expected devices should register, notably `kfr2r09_nor_flash_device`, `kfr2r09_nand_flash_device`, `kfr2r09_sh_keysc_device`, `kfr2r09_sh_lcdc_device`, `kfr2r09_usb0_gadget_device`, `kfr2r09_ceu_device`, ....
