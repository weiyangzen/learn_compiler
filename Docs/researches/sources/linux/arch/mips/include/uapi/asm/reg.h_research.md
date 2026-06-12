# Research: sources/linux/arch/mips/include/uapi/asm/reg.h

## Purpose
Defines the numeric register-slot layout used by MIPS user register dumps, especially exception-frame indexing for 32-bit and 64-bit cases. It complements `ptrace.h` by pinning raw offset conventions.

## Important APIs/Data Structures
Prominent macros/constants: `MIPS32_EF_R0`, `MIPS32_EF_R1`, `MIPS32_EF_R2`, `MIPS32_EF_R3`, `MIPS32_EF_R4`, `MIPS32_EF_R5`, `MIPS32_EF_R6`, `MIPS32_EF_R7`, `MIPS32_EF_R8`, `MIPS32_EF_R9`, `MIPS32_EF_R10`, `MIPS32_EF_R11`.

## Control Flow
Constant definitions only.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used by ptrace, signal-frame decoding, core-dump tooling, and any code indexing raw MIPS register arrays.

## Risks
ABI visible and tightly coupled to actual saved-frame layouts. Mistakes cause tools to read the wrong registers without obvious failures.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
