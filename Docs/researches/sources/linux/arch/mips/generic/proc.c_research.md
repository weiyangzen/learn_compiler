# Research: sources/linux/arch/mips/generic/proc.c

## Purpose
Author: Paul Burton <paul.burton@mips.com>

## Important APIs/Data Structures
Important surface area is mostly declarative content in this file rather than named C entry points.

## Control Flow
Its flow is mostly wrapper-style: it prepares a small data structure or argument list, dispatches into firmware or board hooks, and returns translated status to the caller.

## Dependencies
Direct includes: linux/of.h, asm/bootinfo.h.
Device-tree manipulation relies on libfdt or OF helpers to validate, mutate, and consume FDT blobs.

## Integration Points
This file integrates with the generic MIPS machine framework, device-tree boot path, and board-selection logic in `arch/mips/generic`.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
This file has no standalone unit test hook; validation comes from successful early boot, board detection, firmware handoff, or architecture build coverage for the relevant MIPS configuration.
Compiler warnings, unresolved symbol failures, and boot-time logs around the exported entry points are the practical regression signals.
