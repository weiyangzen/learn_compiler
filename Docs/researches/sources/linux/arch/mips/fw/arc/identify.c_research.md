# Research: sources/linux/arch/mips/fw/arc/identify.c

## Purpose
for more details.

## Important APIs/Data Structures
Functions/macros: string_to_mach, ArcGetChild, prom_identify_arch.
Key structs/enums/typedefs: smatch.

## Control Flow
Main entry points in this file are string_to_mach, ArcGetChild, prom_identify_arch.
Its core flow is table-driven or iterative, walking firmware descriptors, boot arguments, environment variables, or device-tree state and translating them into kernel-facing state.

## Dependencies
Direct includes: linux/bug.h, linux/init.h, linux/kernel.h, linux/types.h, linux/string.h, asm/sgialib.h, asm/bootinfo.h.
Firmware interaction depends on ARC call macros from `asm/sgialib.h` and the PROM vector setup performed by ARC init code.

## Integration Points
This file integrates with the ARC PROM path used on legacy SGI/Jazz/SNI systems through globals such as `prom_flags`, `arcs_cmdline`, `romvec`, and firmware descriptor types.

## Risks
Error handling is intentionally hard-fail in places, so malformed firmware data or an unexpected platform match can stop boot completely.

## Test/Build Signals
This file has no standalone unit test hook; validation comes from successful early boot, board detection, firmware handoff, or architecture build coverage for the relevant MIPS configuration.
Compiler warnings, unresolved symbol failures, and boot-time logs around the exported entry points are the practical regression signals.
