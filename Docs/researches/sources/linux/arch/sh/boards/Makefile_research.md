# Research: sources/linux/arch/sh/boards/Makefile

## Purpose
Maps SH board Kconfig symbols to the concrete board object files and mach-group subdirectories that
should be built.

## Important APIs/Data Structures
Important entries are the `obj-$(CONFIG_SH_...) += board-*.o` rules for direct board files, the
`obj-$(CONFIG_SH_DEVICE_TREE) += of-generic.o` rule, and the many `obj-$(CONFIG_...) += mach-*/`
directory rules.

## Control Flow
Control flow is pure Kbuild selection: when a board symbol is enabled, its corresponding source file
or mach directory participates in the build. Boards implemented as a single setup file are listed
directly here, while more complex platform families are delegated to mach subdirectories.

## Dependencies
Depends on the board symbols defined in `boards/Kconfig` and on Kbuild semantics. It also assumes
that every listed object or directory exists and exports the expected platform code.

## Integration Points
Integration is simple but central: this file is how board choice in Kconfig becomes compiled setup
code. It also separates single-file boards from broader mach families, which affects how platform
support is organized in the tree.

## Risks
The biggest risk is omission or symbol mismatch. A board can be selectable in Kconfig but never
built if its symbol is not wired here, and a typo in either direction would be easy to overlook
until link time or boot testing.

## Test/Build Signals
Build signals are explicit in the `obj-*` lines. No runtime tests live here; correct object
selection is the validation target.
