# Research: sources/linux/arch/mips/include/uapi/asm/Kbuild

## Purpose
Lists which MIPS uapi headers are exported to userspace as part of the build. It is metadata for the kernel header-install pipeline rather than C code.

## Important APIs/Data Structures
The file contributes an include path and guard but no additional API surface in this snapshot.

## Control Flow
Build-time control only: `Kbuild` variables determine which header files appear in exported userspace header sets.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Consumed by the kernel build system’s header export logic.

## Risks
Export-list mistakes either hide required ABI headers from userspace or expose headers that should stay internal.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
