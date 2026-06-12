# Research: sources/linux/arch/arm/mach-exynos/smc.h

## Purpose
This header provides machine-local declarations, register constants, and compile-time contracts for neighboring `mach-exynos` sources.

## Important APIs/Data Structures
Notable constants/macros: `__ASM_ARCH_EXYNOS_SMC_H`, `SMC_CMD_INIT`, `SMC_CMD_INFO`, `SMC_CMD_SLEEP`, `SMC_CMD_CPU1BOOT`, `SMC_CMD_CPU0AFTR`, `SMC_CMD_SAVE`, `SMC_CMD_SHUTDOWN`, `SMC_CMD_C15RESUME`, `SMC_CMD_L2X0CTRL`, `SMC_CMD_L2X0SETUP1`, `SMC_CMD_L2X0SETUP2`, and 8 more..

## Control Flow
The main flow gathers suspend context, programs PMU/clock/DDR state, enters a low-power primitive or secure firmware call, and restores boot vectors, cache state, and wake masks on resume.

## Dependencies
The file also depends on generic ARM machine infrastructure and sibling `mach-exynos` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
This file integrates mainly by being compiled into the machine family and included or invoked by adjacent support files.

## Risks
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- Header drift is risky because register definitions and prototypes are shared contracts; one stale macro can break multiple translation units.

## Test/Build Signals
Build signal: correctness is inferred indirectly from successful compilation of includers and runtime behavior of the constants/prototypes defined here.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
