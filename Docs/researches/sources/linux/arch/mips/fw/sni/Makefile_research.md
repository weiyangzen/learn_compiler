# Research: sources/linux/arch/mips/fw/sni/Makefile

## Purpose
Defines which objects from this directory are built into the MIPS firmware support library and which configuration symbols gate them.

## Important APIs/Data Structures
Important surface area is mostly declarative content in this file rather than named C entry points.

## Control Flow
Build flow is declarative: kbuild evaluates the assignment lines and includes the listed objects only when the referenced configuration symbol is enabled.
Key build assignments in this file are: lib-$(CONFIG_FW_SNIPROM)	+= sniprom.o.

## Dependencies
This file has no C include list of its own; its dependencies are implicit in the kbuild, assembler-preprocessor, or FIT tooling stage that consumes it.

## Integration Points
This file integrates the SNI PROM boot path with generic MIPS bootinfo, early console, and memblock setup.
Its integration point is kbuild: changing symbols or object lists here changes which implementation files can satisfy platform hooks at link time.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
