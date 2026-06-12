# Research: sources/linux/arch/mips/generic/init.c

## Purpose
Author: Paul Burton <paul.burton@mips.com>

## Important APIs/Data Structures
Functions/macros: prom_init, plat_fdt_relocated, plat_mem_setup, device_tree_init, apply_mips_fdt_fixups, plat_time_init, arch_init_irq.
Key structs/enums/typedefs: mips_machine, of_device_id, mips_fdt_fixup, device_node, clk.

## Control Flow
Main entry points in this file are prom_init, plat_fdt_relocated, plat_mem_setup, device_tree_init, apply_mips_fdt_fixups, plat_time_init, arch_init_irq.
Its core flow is table-driven or iterative, walking firmware descriptors, boot arguments, environment variables, or device-tree state and translating them into kernel-facing state.

## Dependencies
Direct includes: linux/clk.h, linux/clocksource.h, linux/init.h, linux/irqchip.h, linux/of_clk.h, linux/of_fdt.h, asm/bootinfo.h, asm/fw/fw.h, asm/irq_cpu.h, asm/machine.h, asm/mips-cps.h, asm/prom.h, ....
Device-tree manipulation relies on libfdt or OF helpers to validate, mutate, and consume FDT blobs.

## Integration Points
This file integrates with the generic MIPS machine framework, device-tree boot path, and board-selection logic in `arch/mips/generic`.

## Risks
Error handling is intentionally hard-fail in places, so malformed firmware data or an unexpected platform match can stop boot completely.

## Test/Build Signals
This file has no standalone unit test hook; validation comes from successful early boot, board detection, firmware handoff, or architecture build coverage for the relevant MIPS configuration.
Compiler warnings, unresolved symbol failures, and boot-time logs around the exported entry points are the practical regression signals.
