# Research: sources/linux/arch/arm/mach-dove/mpp.h

## Purpose
This header provides machine-local declarations, register constants, and compile-time contracts for neighboring `mach-dove` sources.

## Important APIs/Data Structures
Named data structures: `dove_mpp_grp_idx`.
Notable constants/macros: `__ARCH_DOVE_MPP_CODED_H`, `MPP`, `MPP0_GPIO0`, `MPP0_UA2_RTSn`, `MPP0_SDIO0_CD`, `MPP0_LCD0_PWM`, `MPP1_GPIO1`, `MPP1_UA2_CTSn`, `MPP1_SDIO0_WP`, `MPP1_LCD1_PWM`, `MPP2_GPIO2`, `MPP2_SATA_PRESENT`, and 122 more..

## Control Flow
The main flow gathers suspend context, programs PMU/clock/DDR state, enters a low-power primitive or secure firmware call, and restores boot vectors, cache state, and wake masks on resume.

## Dependencies
The file also depends on generic ARM machine infrastructure and sibling `mach-dove` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
This file integrates mainly by being compiled into the machine family and included or invoked by adjacent support files.

## Risks
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- Header drift is risky because register definitions and prototypes are shared contracts; one stale macro can break multiple translation units.

## Test/Build Signals
Build signal: correctness is inferred indirectly from successful compilation of includers and runtime behavior of the constants/prototypes defined here.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
