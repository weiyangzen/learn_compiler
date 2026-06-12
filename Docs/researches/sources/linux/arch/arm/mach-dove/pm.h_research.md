# Research: sources/linux/arch/arm/mach-dove/pm.h

## Purpose
This header provides machine-local declarations, register constants, and compile-time contracts for neighboring `mach-dove` sources.

## Important APIs/Data Structures
Notable constants/macros: `__ASM_ARCH_PM_H`, `CLOCK_GATING_CONTROL`, `CLOCK_GATING_BIT_USB0`, `CLOCK_GATING_BIT_USB1`, `CLOCK_GATING_BIT_GBE`, `CLOCK_GATING_BIT_SATA`, `CLOCK_GATING_BIT_PCIE0`, `CLOCK_GATING_BIT_PCIE1`, `CLOCK_GATING_BIT_SDIO0`, `CLOCK_GATING_BIT_SDIO1`, `CLOCK_GATING_BIT_NAND`, `CLOCK_GATING_BIT_CAMERA`, and 33 more..

## Control Flow
The main flow gathers suspend context, programs PMU/clock/DDR state, enters a low-power primitive or secure firmware call, and restores boot vectors, cache state, and wake masks on resume.

## Dependencies
Direct code dependencies: `asm/errno.h`, `irqs.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-dove` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
This file integrates mainly by being compiled into the machine family and included or invoked by adjacent support files.

## Risks
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- Header drift is risky because register definitions and prototypes are shared contracts; one stale macro can break multiple translation units.
- Host bridge setup must match hardware windows and interrupt routing exactly or device enumeration and BAR access will malfunction.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Runtime signal: suspend/resume coverage requires exercising platform low-power states, not just a successful compile.
Build signal: correctness is inferred indirectly from successful compilation of includers and runtime behavior of the constants/prototypes defined here.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
