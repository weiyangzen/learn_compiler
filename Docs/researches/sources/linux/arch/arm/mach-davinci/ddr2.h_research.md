# Research: sources/linux/arch/arm/mach-davinci/ddr2.h

## Purpose
This header provides machine-local declarations, register constants, and compile-time contracts for neighboring `mach-davinci` sources.

## Important APIs/Data Structures
Notable constants/macros: `DDR2_SDRCR_OFFSET`, `DDR2_SRPD_BIT`, `DDR2_MCLKSTOPEN_BIT`, `DDR2_LPMODEN_BIT`.

## Control Flow
Control flow is minimal and mostly declarative, with surrounding ARM machine infrastructure consuming what this file defines.

## Dependencies
The file also depends on generic ARM machine infrastructure and sibling `mach-davinci` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
This file integrates mainly by being compiled into the machine family and included or invoked by adjacent support files.

## Risks
- Header drift is risky because register definitions and prototypes are shared contracts; one stale macro can break multiple translation units.

## Test/Build Signals
Build signal: correctness is inferred indirectly from successful compilation of includers and runtime behavior of the constants/prototypes defined here.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
