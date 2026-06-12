# Research: sources/linux/arch/mips/include/uapi/asm/auxvec.h

## Purpose
Defines the MIPS-specific auxiliary vector entries contributed to process startup state. It documents the extra AT values userspace may observe.

## Important APIs/Data Structures
Prominent macros/constants: `AT_SYSINFO_EHDR`, `AT_VECTOR_SIZE_ARCH`.

## Control Flow
Compile-time constants only.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used by ELF loader/startup code and userspace libc/tooling that reads auxv entries.

## Risks
ABI visible but small surface. The main issue is keeping vector size and IDs synchronized with actual auxv emission.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
