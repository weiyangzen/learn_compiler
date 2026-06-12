# Research: sources/linux/arch/x86/kernel/cpu/mtrr/Makefile

## Purpose
This makefile defines the compilation composition of the x86 MTRR subsystem. It tells Kbuild which generic and legacy/vendor-specific source files are part of the MTRR object set.

## Important APIs/Data Structures
- `obj-y := mtrr.o if.o generic.o cleanup.o`: the always-built core of the subsystem.
- `obj-$(CONFIG_X86_32) += amd.o cyrix.o centaur.o legacy.o`: 32-bit-only legacy/vendor backends and suspend/resume support.

## Control Flow
There is no runtime flow. At build time, Kbuild always includes the common MTRR management, user interface, generic x86 MTRR backend, and cleanup logic. On 32-bit x86, it additionally compiles the K6/Cyrix/Centaur backends and legacy syscore wrapper.

## Dependencies
- Depends on the surrounding Kbuild environment and the `CONFIG_X86_32` configuration symbol.

## Integration Points
- Binds the listed MTRR source files into the final architecture object graph.
- Encodes that AMD/Cyrix/Centaur non-generic backends are considered 32-bit legacy support here.

## Risks
- Misclassifying files between always-built and `CONFIG_X86_32`-gated lists would either break 64-bit builds or omit required 32-bit behavior.
- The makefile implicitly documents subsystem structure; divergence from actual runtime assumptions would be confusing during maintenance.

## Test/Build Signals
- Build signal: successful Kbuild linkage confirms that the object partitioning and config guards are consistent.
- Configuration signal: `CONFIG_X86_32` changes the compiled subsystem surface materially by adding legacy backends.
