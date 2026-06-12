# Research: sources/linux/arch/um/os-Linux/skas/Makefile

## Purpose
- Builds the Linux-host SKAS support objects that talk to traced helper processes and syscall stubs.

## Important APIs/Data Structures
- Build-facing assignments: `obj-y := mem.o process.o`, `USER_OBJS := $(obj-y)`, `include $(srctree)/arch/um/scripts/Makefile.rules`.

## Control Flow
- This Makefile just declares the SKAS host objects and flags them for user-side object generation through the shared UML rules.

## Dependencies
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.
- Its dependencies are other Kbuild variables and the included shared UML make rules rather than runtime libraries.

## Integration Points
- Integrates directly with traced helper processes, syscall stubs, and mm context bookkeeping used by SKAS mode.

## Risks
- A small-looking build-script or linker-script edit can silently affect many unrelated objects because the scope is architectural rather than local.

## Test/Build Signals
- Primary validation is successful compilation and linkage of UML-related targets that consume this file.
