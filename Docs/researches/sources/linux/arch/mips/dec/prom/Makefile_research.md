# Research: sources/linux/arch/mips/dec/prom/Makefile

## Purpose
- Declares the DEC PROM support objects linked into the architecture, with optional early exception code for R3000 builds.

## Important APIs and Data Structures
- `lib-y` always includes `init.o`, `memory.o`, `cmdline.o`, `identify.o`, and `console.o`.
- `lib-$(CONFIG_CPU_R3000)` optionally adds `locore.o`.

## Control Flow
- The base PROM library is always present; early exception support is only compiled for R3000-class CPUs.

## Dependencies
- Depends on Kbuild and the referenced PROM support files.

## Integration Points
- Defines the PROM helper library that boot-time DEC code consumes.

## Risks
- Omitting `locore.o` on R3000 builds would break early memory probing that relies on its exception stub.

## Test/Build Signals
- Build signal is correct inclusion of `locore.o` only on R3000 configurations.
