# Research: sources/linux/arch/mips/generic/irq.c

## Purpose
Author: Paul Burton <paul.burton@mips.com>

## Important APIs/Data Structures
Functions/macros: get_c0_fdc_int, get_c0_perfcount_int, get_c0_compare_int.

## Control Flow
Main entry points in this file are get_c0_fdc_int, get_c0_perfcount_int, get_c0_compare_int.
Its flow is mostly wrapper-style: it prepares a small data structure or argument list, dispatches into firmware or board hooks, and returns translated status to the caller.

## Dependencies
Direct includes: linux/clk.h, linux/clk-provider.h, linux/clocksource.h, linux/init.h, linux/types.h, asm/irq.h, asm/mips-cps.h, asm/time.h.

## Integration Points
This file integrates with the generic MIPS machine framework, device-tree boot path, and board-selection logic in `arch/mips/generic`.

## Risks
Error handling is intentionally hard-fail in places, so malformed firmware data or an unexpected platform match can stop boot completely.

## Test/Build Signals
This file has no standalone unit test hook; validation comes from successful early boot, board detection, firmware handoff, or architecture build coverage for the relevant MIPS configuration.
Compiler warnings, unresolved symbol failures, and boot-time logs around the exported entry points are the practical regression signals.
