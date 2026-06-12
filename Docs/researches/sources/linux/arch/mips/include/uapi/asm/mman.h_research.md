# Research: sources/linux/arch/mips/include/uapi/asm/mman.h

## Purpose
Defines MIPS userspace memory-protection and mapping flag values. It is the numeric ABI for `mmap`, `mprotect`, and related calls.

## Important APIs/Data Structures
Prominent macros/constants: `PROT_NONE`, `PROT_READ`, `PROT_WRITE`, `PROT_EXEC`, `PROT_SEM`, `PROT_GROWSDOWN`, `PROT_GROWSUP`, `MAP_TYPE`, `MAP_FIXED`, `MAP_RENAME`, `MAP_AUTOGROW`, `MAP_LOCAL`.

## Control Flow
Constant definitions only.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used by libc, applications, and kernel MM syscalls.

## Risks
ABI critical: wrong flag values silently change userspace memory-mapping behavior.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
