# Research: sources/linux/arch/arm/mach-davinci/hardware.h

## Purpose
This header provides machine-local declarations, register constants, and compile-time contracts for neighboring `mach-davinci` sources.

## Important APIs/Data Structures
Notable constants/macros: `__ASM_ARCH_HARDWARE_H`, `IO_PHYS`, `IO_OFFSET`, `IO_SIZE`, `IO_VIRT`, `io_v2p`, `__IO_ADDRESS`, `IO_ADDRESS`.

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
