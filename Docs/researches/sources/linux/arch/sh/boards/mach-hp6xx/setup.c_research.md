# Research: sources/linux/arch/sh/boards/mach-hp6xx/setup.c

## Purpose
This file is the main board-support description for `mach-hp6xx`. It turns linux/arch/sh/boards/hp6xx/setup.c Copyright (C) 2002 Andriy Skulysh Copyright (C) 2007 Kristoffer Ericson <Kristoffer_e1@hotmail.com> Setup code for HP620/HP660/HP680/HP690 (internal peripherials only) into concrete Linux devices, resources, clocks, GPIO wiring, machine-vector hooks, and power-management callbacks.

## Important APIs/data structures
Key functions include `dac_audio_start`, `dac_audio_stop`. Important platform devices are `cf_ide_device`, `jornadakbd_device`, `dac_audio_device`. Resource tables include `cf_ide_resources`. Machine-vector hooks are carried by `mv_hp6xx`. Notable kernel-facing APIs used here are `platform_add_devices`, `device_initcall`.

## Control flow
Control flow is front-loaded into early boot. Static tables are defined first, setup helpers adjust pins or clocks, and initcall or machine-vector hooks finally register devices, reserve memory, or install board callbacks once the relevant kernel stage is reached.

## Dependencies
Key header dependencies are `linux/types.h`, `linux/init.h`, `linux/platform_device.h`, `linux/irq.h`, `linux/sh_intc.h`, `sound/sh_dac_audio.h`, `asm/hd64461.h`, `asm/io.h`, .... It also depends on kernel services reached through `platform_add_devices`, `device_initcall`. Most board files here are also coupled to fixed physical addresses, GPIO numbers, IRQ definitions, and platform data declared by SH machine headers.

## Integration points
Integration happens at the boundary between SH board code and generic kernel subsystems: Initcall entry points include `hp6xx_devices_setup`; device registration reaches `cf_ide_device`, `jornadakbd_device`, `dac_audio_device`; machine-vector attachment uses `mv_hp6xx`.

## Risks
The code is tightly coupled to fixed board wiring, so stale addresses, GPIO numbers, or IRQ mappings are the primary regression risk. Setup files also risk boot-order bugs because clocks, regulators, memory reservations, and platform devices are registered across several init stages.

## Test/build signals
Test and build signals are mostly board-level rather than unit-level: boot should reach init hooks such as `hp6xx_devices_setup`; expected devices should register, notably `cf_ide_device`, `jornadakbd_device`, `dac_audio_device`.
