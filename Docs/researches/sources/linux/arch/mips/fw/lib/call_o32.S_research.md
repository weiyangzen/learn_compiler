# Research: sources/linux/arch/mips/fw/lib/call_o32.S

## Purpose
Implements low-level assembly support used by MIPS firmware or boot code.

## Important APIs/Data Structures
Important macros/constants: O32_SZREG, O32_ARGC, O32_STATC, O32_ARGSZ, O32_STATSZ, O32_SPSZ, O32_FRAMESZ, O32_NFRAMESZ.

## Control Flow
Control flow is encoded directly in assembly and calling-convention macros rather than C helpers.

## Dependencies
Direct includes: asm/asm.h, asm/regdef.h.

## Integration Points
This file sits in the shared firmware helper layer and is reused by multiple firmware backends through common command-line and ABI bridge code.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
This file has no standalone unit test hook; validation comes from successful early boot, board detection, firmware handoff, or architecture build coverage for the relevant MIPS configuration.
Compiler warnings, unresolved symbol failures, and boot-time logs around the exported entry points are the practical regression signals.
