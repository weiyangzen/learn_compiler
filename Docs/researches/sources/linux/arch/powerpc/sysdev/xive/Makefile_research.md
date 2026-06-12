# Research: sources/linux/arch/powerpc/sysdev/xive/Makefile

## Purpose
Declares the object composition of the PowerPC XIVE subsystem.

## Important APIs/Data Structures
The build rules are unconditional `common.o`, conditional `native.o` under `CONFIG_PPC_XIVE_NATIVE`, and conditional `spapr.o` under `CONFIG_PPC_XIVE_SPAPR`. There are no runtime structures in this file.

## Control Flow
Kbuild includes `common.o` whenever the directory is entered, then conditionally appends the native or sPAPR backend objects depending on the resolved configuration symbols.

## Dependencies
Depends on the XIVE Kconfig symbols and on the presence of the backend source files referenced by the build rules.

## Integration Points
This Makefile is the build-time handoff between XIVE configuration and the actual compiled backend implementation.

## Risks
The file is simple, but stale symbol names or backend file renames would silently break expected subsystem composition.

## Test/Build Signals
The signal is whether a given configuration emits the expected `common.o`, `native.o`, and/or `spapr.o` objects. No runtime tests are defined here.
