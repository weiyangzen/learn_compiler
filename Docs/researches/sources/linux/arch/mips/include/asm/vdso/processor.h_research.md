# Research: sources/linux/arch/mips/include/asm/vdso/processor.h

## Purpose
Provides the MIPS VDSO definition of `cpu_relax()`. It is a minimal processor helper tailored for userspace VDSO code.

## Important APIs/Data Structures
Prominent macros/constants: `cpu_relax`.

## Control Flow
Macro-only compile-time behavior.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used by spin/retry loops inside VDSO code.

## Risks
Low direct risk; the main concern is emitting an instruction sequence valid for the supported user ISA set.

## Test/Build Signals
Build behavior depends on `CONFIG_CPU_LOONGSON64`. The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
