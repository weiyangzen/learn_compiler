# Research: sources/linux/arch/arm/vfp/Makefile

## Purpose
This makefile assembles the ARM VFP support subsystem from its hardware, emulation, and management components. It is the build entry point for the legacy ARM VFP/NEON runtime.

## Important APIs/data structures
- `obj-y += vfpmodule.o vfphw.o vfpsingle.o vfpdouble.o`: always-built object list for ARM VFP support.
- Commented debug toggles:
  - `ccflags-y := -DDEBUG`
  - `asflags-y := -DDEBUG`

## Control flow
Build-time only. Kbuild always compiles the VFP state manager (`vfpmodule.c`), low-level register save/restore assembly (`vfphw.S`), and software-emulation helpers for single and double precision (`vfpsingle.c`, `vfpdouble.c`).

## Dependencies
- Standard kbuild object aggregation.
- Source files in the same directory plus ARM VFP configuration symbols referenced inside those sources.

## Integration points
- Produces the core ARM floating-point subsystem used by exception handlers, context switching, user signal state save/restore, and optional kernel-mode NEON support.

## Risks
- Object ordering and inclusion matter because this is a tightly-coupled subsystem spanning assembly and C.
- The commented debug flags indicate the codebase has heavy diagnostic paths that are normally disabled.

## Test/build signals
- Successful build of all four objects is the main signal.
- Any symbol mismatch across C and assembly files will fail at compile or link time.
