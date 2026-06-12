# Research: sources/linux/arch/mips/include/uapi/asm/param.h

## Purpose
Exports MIPS-specific process/system parameter values on top of the generic set, notably `EXEC_PAGESIZE`. It is part of the userspace ABI surface.

## Important APIs/Data Structures
Prominent macros/constants: `EXEC_PAGESIZE`.

## Control Flow
Compile-time constants only.

## Dependencies
Direct dependencies: `asm-generic/param.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by libc and applications expecting kernel-exported system parameters.

## Risks
Small but ABI visible. Wrong page-size constants break loader and memory assumptions.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
