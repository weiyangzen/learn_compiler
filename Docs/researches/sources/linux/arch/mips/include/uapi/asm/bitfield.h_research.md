# Research: sources/linux/arch/mips/include/uapi/asm/bitfield.h

## Purpose
Provides portable bitfield layout helpers used by the MIPS instruction-format descriptions in uapi headers. It abstracts endian-sensitive bitfield declaration patterns.

## Important APIs/Data Structures
Prominent macros/constants: `__BITFIELD_FIELD`.

## Control Flow
Compile-time macro expansion only.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Direct dependency of `uapi/asm/inst.h` and any userspace/kernel code that wants architecture-accurate packed instruction bitfields.

## Risks
Bitfield layout mismatches quietly corrupt instruction decoding across all consumers.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
