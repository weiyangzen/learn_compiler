# Research: sources/linux/arch/mips/include/asm/vdso/clocksource.h

## Purpose
Defines which generic VDSO clock modes are valid on MIPS. It is a minimal arch adapter layer for generic VDSO timekeeping code.

## Important APIs/Data Structures
Prominent macros/constants: `VDSO_ARCH_CLOCKMODES`.

## Control Flow
Compile-time constant selection only through `VDSO_ARCH_CLOCKMODES`.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Included by VDSO gettimeofday code and generic VDSO clocksource helpers.

## Risks
Low surface area, but wrong clock-mode exposure can route userspace to unsupported fast paths.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
