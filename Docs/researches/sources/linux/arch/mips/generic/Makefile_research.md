# Research: sources/linux/arch/mips/generic/Makefile

## Purpose
Defines which objects from this directory are built into the MIPS firmware support library and which configuration symbols gate them.

## Important APIs/Data Structures
Important surface area is mostly declarative content in this file rather than named C entry points.

## Control Flow
Build flow is declarative: kbuild evaluates the assignment lines and includes the listed objects only when the referenced configuration symbol is enabled.
Key build assignments in this file are: obj-$(CONFIG_MACH_GENERIC_CORE) += init.o; obj-$(CONFIG_MACH_GENERIC_CORE) += irq.o; obj-$(CONFIG_MACH_GENERIC_CORE) += proc.o; obj-$(CONFIG_YAMON_DT_SHIM)		+= yamon-dt.o; obj-$(CONFIG_LEGACY_BOARD_SEAD3)	+= board-sead3.o; obj-$(CONFIG_LEGACY_BOARD_OCELOT)	+= board-ocelot.o; obj-$(CONFIG_MACH_INGENIC)			+= board-ingenic.o; obj-$(CONFIG_VIRT_BOARD_RANCHU)		+= board-ranchu.o.

## Dependencies
This file has no C include list of its own; its dependencies are implicit in the kbuild, assembler-preprocessor, or FIT tooling stage that consumes it.

## Integration Points
This file integrates with the generic MIPS machine framework, device-tree boot path, and board-selection logic in `arch/mips/generic`.
Its integration point is kbuild: changing symbols or object lists here changes which implementation files can satisfy platform hooks at link time.

## Risks
Most risk lies in architectural coupling: callers assume these macros, constants, or wrapper contracts are exact, so small ABI changes can have wide fallout.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
