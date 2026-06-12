# Research: sources/linux/drivers/clk/mmp/Makefile

## Purpose
This Makefile defines how the Marvell/MMP clock subsystem is built. It includes the always-built generic MMP clock helper objects and conditionally appends reset support and SoC-specific providers.

## Important APIs/Data Structures
The important build declarations are the unconditional `obj-y` line for helper sources such as `clk-apbc.o` and `clk-apmu.o`, plus conditional object lists for reset support, device-tree providers, MMP2 audio support, PXA1908 support, and PXA1928 support. There are no runtime structures here.

## Control Flow
Kbuild always compiles the common helper implementations, then adds optional provider files depending on the configuration symbols. That means `clk-apbc.c` and `clk-apmu.c` act as shared primitives for several MMP SoC drivers rather than standalone selectable features.

## Dependencies
This file depends on configuration symbols from the MMP clock Kconfig files and wider architecture configuration. It assumes the listed source files provide all required symbols for each selected SoC family.

## Integration Points
It integrates directly with the helper implementations in the same directory and with the configuration symbols that select additional SoC providers. Any source split or rename in the MMP clock subtree must be mirrored here.

## Risks
Since some helper objects are always built, API drift in those helpers can affect many MMP configurations at once. The other risk is incomplete conditional lists: adding a new PXA1908 helper without updating this file would compile successfully only in subsets that do not need the missing object.

## Test/Build Signals
The main signal is Kbuild output under different configurations. A healthy file pulls in the expected generic helpers on every build and the expected SoC-specific objects only when their symbols are enabled.
