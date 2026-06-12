# Research: sources/linux/arch/m68k/Kbuild

## Purpose
Top-level m68k Kbuild dispatcher that decides which architecture subdirectories are built for a given configuration.

## Important APIs/Data Structures
Uses standard Kbuild `obj-y` and `obj-$(CONFIG_...)` assignments to select directories such as `amiga/`, `atari/`, `apollo/`, `68000/`, `coldfire/`, and FPU emulation helper trees.

## Control Flow
There is no runtime flow. During build graph expansion, Kbuild includes `kernel/` and `mm/` unconditionally, then conditionally descends into platform directories based on config symbols.

## Dependencies
Depends on symbols defined in the local Kconfig files and on each subdirectory providing a compatible Makefile/Kbuild.

## Integration Points
This file is the bridge from global kernel build logic into the arch/m68k tree. Every listed platform file in this work item is reachable because of one of the selectors declared here.

## Risks
A missing or incorrect `obj-$(CONFIG_...)` line silently drops whole platform support from the build. Because selection is config-driven, symbol naming drift between Kconfig and Kbuild is a common failure mode.

## Test/Build Signals
The signal is whether the expected subdirectories appear in the compile for a given defconfig. `CONFIG_M68000`, `CONFIG_AMIGA`, `CONFIG_ATARI`, and `CONFIG_APOLLO` are especially relevant to this subset.
