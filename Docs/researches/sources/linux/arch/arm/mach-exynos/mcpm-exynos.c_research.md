# Research: sources/linux/arch/arm/mach-exynos/mcpm-exynos.c

## Purpose
This source file implements SMP and CPU lifecycle support for `mach-exynos`, including secondary CPU release, power sequencing, or hotplug behavior.

## Important APIs/Data Structures
Primary routines: `exynos_cpu_powerup`, `exynos_cluster_powerup`, `exynos_cpu_powerdown_prepare`, `exynos_cluster_powerdown_prepare`, `exynos_cpu_cache_disable`, `exynos_cluster_cache_disable`, `exynos_wait_for_powerdown`, `exynos_cpu_is_up`, `exynos_pm_power_up_setup`, `exynos_mcpm_setup_entry_point`, and 1 more..
Named data structures: `device_node`.
Notable constants/macros: `EXYNOS5420_CPUS_PER_CLUSTER`, `EXYNOS5420_NR_CLUSTERS`, `EXYNOS5420_ENABLE_AUTOMATIC_CORE_DOWN`, `EXYNOS5420_USE_ARM_CORE_DOWN_STATE`, `EXYNOS5420_USE_L2_COMMON_UP_STATE`, `exynos_v7_exit_coherency_flush`.

## Control Flow
The main path prepares shared CPU state, writes a boot vector or power-control registers, issues a wake/reset event, and waits for a secondary core handshake. Hotplug paths mirror this with cache flushes, WFI, and power-state polling.

## Dependencies
Direct code dependencies: `linux/arm-cci.h`, `linux/delay.h`, `linux/io.h`, `linux/of_address.h`, `linux/syscore_ops.h`, `linux/soc/samsung/exynos-regs-pmu.h`, `asm/cputype.h`, `asm/cp15.h`, `asm/mcpm.h`, `asm/smp_plat.h`, `common.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-exynos` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `exynos_cpu_powerup`, `exynos_cluster_powerup`, `exynos_cpu_powerdown_prepare`, `exynos_cluster_powerdown_prepare`, `exynos_cpu_cache_disable`, `exynos_cluster_cache_disable`, `exynos_wait_for_powerdown`, `exynos_cpu_is_up`, and 3 more. when those symbols are referenced from other files or callback tables.
Device-tree integration is explicit through OF helpers, device-node lookups, or compatible-table declarations.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.

## Test/Build Signals
Runtime signal: suspend/resume coverage requires exercising platform low-power states, not just a successful compile.
Runtime signal: SMP validation requires booting with multiple CPUs online and, where applicable, exercising CPU hotplug paths.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
