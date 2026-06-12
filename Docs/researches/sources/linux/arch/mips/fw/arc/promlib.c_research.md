# Research: sources/linux/arch/mips/fw/arc/promlib.c

## Purpose
for more details.

## Important APIs/Data Structures
Functions/macros: prom_putchar, prom_getchar.
Important macros/constants: O32_STATIC.

## Control Flow
Main entry points in this file are prom_putchar, prom_getchar.
Its core flow is table-driven or iterative, walking firmware descriptors, boot arguments, environment variables, or device-tree state and translating them into kernel-facing state.

## Dependencies
Direct includes: linux/kernel.h, asm/sgialib.h, asm/bcache.h, asm/setup.h.

## Integration Points
This file integrates with the ARC PROM path used on legacy SGI/Jazz/SNI systems through globals such as `prom_flags`, `arcs_cmdline`, `romvec`, and firmware descriptor types.

## Risks
Hardware register assumptions are platform-specific; a wrong constant, mapping, or CPU-feature assumption can produce silent early-boot hangs.

## Test/Build Signals
This file has no standalone unit test hook; validation comes from successful early boot, board detection, firmware handoff, or architecture build coverage for the relevant MIPS configuration.
Compiler warnings, unresolved symbol failures, and boot-time logs around the exported entry points are the practical regression signals.
