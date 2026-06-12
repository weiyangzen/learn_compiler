# Research: sources/linux/arch/mips/generic/board-ocelot.c

## Purpose
Microsemi MIPS SoC support

## Important APIs/Data Structures
Functions/macros: ocelot_detect, ocelot_earlyprintk_init, ocelot_late_init.
Important macros/constants: DEVCPU_GCB_CHIP_REGS_CHIP_ID, CHIP_ID_PART_ID, OCELOT_PART_ID, UART_UART.

## Control Flow
Main entry points in this file are ocelot_detect, ocelot_earlyprintk_init, ocelot_late_init.
Its flow is mostly wrapper-style: it prepares a small data structure or argument list, dispatches into firmware or board hooks, and returns translated status to the caller.

## Dependencies
Direct includes: linux/string.h, asm/machine.h, asm/prom.h.

## Integration Points
This file integrates with the generic MIPS machine framework, device-tree boot path, and board-selection logic in `arch/mips/generic`.

## Risks
String and buffer handling is early-boot and lightly abstracted, so incorrect firmware-provided lengths or assumptions could truncate, overrun, or silently mis-shape boot parameters.
Hardware register assumptions are platform-specific; a wrong constant, mapping, or CPU-feature assumption can produce silent early-boot hangs.

## Test/Build Signals
This file has no standalone unit test hook; validation comes from successful early boot, board detection, firmware handoff, or architecture build coverage for the relevant MIPS configuration.
Compiler warnings, unresolved symbol failures, and boot-time logs around the exported entry points are the practical regression signals.
