# Research: sources/linux/arch/arm/mach-exynos/common.h

## Purpose
This header provides machine-local declarations, register constants, and compile-time contracts for neighboring `mach-exynos` sources.

## Important APIs/Data Structures
Primary routines: `IS_SAMSUNG_CPU`, `pmu_raw_writel`, `pmu_raw_readl`.
Notable constants/macros: `__ARCH_ARM_MACH_EXYNOS_COMMON_H`, `EXYNOS3250_SOC_ID`, `EXYNOS3_SOC_MASK`, `EXYNOS4210_CPU_ID`, `EXYNOS4212_CPU_ID`, `EXYNOS4412_CPU_ID`, `EXYNOS4_CPU_MASK`, `EXYNOS5250_SOC_ID`, `EXYNOS5410_SOC_ID`, `EXYNOS5420_SOC_ID`, `EXYNOS5800_SOC_ID`, `EXYNOS5_SOC_MASK`, and 7 more..

## Control Flow
The main path prepares shared CPU state, writes a boot vector or power-control registers, issues a wake/reset event, and waits for a secondary core handshake. Hotplug paths mirror this with cache flushes, WFI, and power-state polling.

## Dependencies
Direct code dependencies: `linux/platform_data/cpuidle-exynos.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-exynos` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `IS_SAMSUNG_CPU`, `pmu_raw_writel`, `pmu_raw_readl` when those symbols are referenced from other files or callback tables.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- Header drift is risky because register definitions and prototypes are shared contracts; one stale macro can break multiple translation units.

## Test/Build Signals
Build signal: correctness is inferred indirectly from successful compilation of includers and runtime behavior of the constants/prototypes defined here.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
