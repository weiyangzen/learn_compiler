# Research: sources/linux/arch/mips/include/uapi/asm/sgidefs.h

## Purpose
Defines the canonical MIPS ISA level and ABI-selection constants used across many exported headers. It is the vocabulary for distinguishing ISA and ABI variants.

## Important APIs/Data Structures
Prominent macros/constants: `_MIPS_ISA_MIPS1`, `_MIPS_ISA_MIPS2`, `_MIPS_ISA_MIPS3`, `_MIPS_ISA_MIPS4`, `_MIPS_ISA_MIPS5`, `_MIPS_ISA_MIPS32`, `_MIPS_ISA_MIPS64`, `_MIPS_SIM_ABI32`, `_MIPS_SIM_NABI32`, `_MIPS_SIM_ABI64`.

## Control Flow
Constant definitions only.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Heavily reused by many MIPS headers and userspace code that needs to reason about `_MIPS_SIM` or ISA levels.

## Risks
Foundational ABI metadata. Wrong values cascade into compile-time and runtime incompatibilities across the stack.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
