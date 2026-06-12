# Research: sources/linux/arch/mips/generic/board-ingenic.c

## Purpose
Support for Ingenic SoCs

## Important APIs/Data Structures
Functions/macros: ingenic_force_12M_ext, ingenic_wait_instr, ingenic_halt, ingenic_pm_enter, ingenic_pm_init.
Key structs/enums/typedefs: of_device_id, platform_suspend_ops.
Important macros/constants: INGENIC_CGU_BASE, JZ4750_CGU_CPCCR_ECS, JZ4760_CGU_CPCCR_ECS.

## Control Flow
Main entry points in this file are ingenic_force_12M_ext, ingenic_wait_instr, ingenic_halt, ingenic_pm_enter, ingenic_pm_init.
Its core flow is table-driven or iterative, walking firmware descriptors, boot arguments, environment variables, or device-tree state and translating them into kernel-facing state.

## Dependencies
Direct includes: linux/clk.h, linux/of.h, linux/of_address.h, linux/of_fdt.h, linux/pm.h, linux/sizes.h, linux/suspend.h, linux/types.h, asm/bootinfo.h, asm/io.h, asm/machine.h, asm/reboot.h.
Device-tree manipulation relies on libfdt or OF helpers to validate, mutate, and consume FDT blobs.

## Integration Points
This file integrates with the generic MIPS machine framework, device-tree boot path, and board-selection logic in `arch/mips/generic`.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
This file has no standalone unit test hook; validation comes from successful early boot, board detection, firmware handoff, or architecture build coverage for the relevant MIPS configuration.
Compiler warnings, unresolved symbol failures, and boot-time logs around the exported entry points are the practical regression signals.
