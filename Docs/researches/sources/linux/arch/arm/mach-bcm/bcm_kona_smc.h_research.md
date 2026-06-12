# Research: sources/linux/arch/arm/mach-bcm/bcm_kona_smc.h

## Purpose
This header provides machine-local declarations, register constants, and compile-time contracts for neighboring `mach-bcm` sources.

## Important APIs/Data Structures
Notable constants/macros: `BCM_KONA_SMC_H`, `SSAPI_ENABLE_L2_CACHE`, `SEC_ROM_RET_OK`, `SEC_EXIT_NORMAL`.

## Control Flow
Control flow is minimal and mostly declarative, with surrounding ARM machine infrastructure consuming what this file defines.

## Dependencies
Direct code dependencies: `linux/types.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-bcm` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
This file integrates mainly by being compiled into the machine family and included or invoked by adjacent support files.

## Risks
- Header drift is risky because register definitions and prototypes are shared contracts; one stale macro can break multiple translation units.

## Test/Build Signals
Build signal: correctness is inferred indirectly from successful compilation of includers and runtime behavior of the constants/prototypes defined here.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
