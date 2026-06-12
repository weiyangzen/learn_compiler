# Research: sources/linux/arch/mips/fw/arc/arc_con.c

## Purpose
Wrap-around code for a console using the

## Important APIs/Data Structures
Functions/macros: prom_console_write, prom_console_setup, arc_console_init.
Key structs/enums/typedefs: console.

## Control Flow
Main entry points in this file are prom_console_write, prom_console_setup, arc_console_init.
Its core flow is table-driven or iterative, walking firmware descriptors, boot arguments, environment variables, or device-tree state and translating them into kernel-facing state.

## Dependencies
Direct includes: linux/tty.h, linux/major.h, linux/init.h, linux/console.h, linux/fs.h, asm/setup.h, asm/sgialib.h.

## Integration Points
This file integrates with the ARC PROM path used on legacy SGI/Jazz/SNI systems through globals such as `prom_flags`, `arcs_cmdline`, `romvec`, and firmware descriptor types.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
This file has no standalone unit test hook; validation comes from successful early boot, board detection, firmware handoff, or architecture build coverage for the relevant MIPS configuration.
Compiler warnings, unresolved symbol failures, and boot-time logs around the exported entry points are the practical regression signals.
