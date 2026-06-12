# Research: sources/linux/arch/arm/mach-exynos/pm.c

## Purpose
This source file implements SMP and CPU lifecycle support for `mach-exynos`, including secondary CPU release, power sequencing, or hotplug behavior.

## Important APIs/Data Structures
Primary routines: `exynos_cpu_save_register`, `exynos_cpu_restore_register`, `exynos_pm_central_suspend`, `exynos_pm_central_resume`, `exynos_set_wakeupmask`, `exynos_cpu_set_boot_vector`, `exynos_aftr_finisher`, `exynos_enter_aftr`, `exynos_cpu0_enter_aftr`, `exynos_wfi_finisher`, and 3 more..
Named data structures: `cpuidle_exynos_data`.
Notable constants/macros: `S5P_CHECK_AFTR`.

## Control Flow
The main path prepares shared CPU state, writes a boot vector or power-control registers, issues a wake/reset event, and waits for a secondary core handshake. Hotplug paths mirror this with cache flushes, WFI, and power-state polling.

## Dependencies
Direct code dependencies: `linux/init.h`, `linux/suspend.h`, `linux/cpu_pm.h`, `linux/io.h`, `linux/of.h`, `linux/soc/samsung/exynos-regs-pmu.h`, `linux/soc/samsung/exynos-pmu.h`, `asm/firmware.h`, `asm/smp_scu.h`, `asm/suspend.h`, `asm/cacheflush.h`, `common.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-exynos` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `exynos_cpu_save_register`, `exynos_cpu_restore_register`, `exynos_pm_central_suspend`, `exynos_pm_central_resume`, `exynos_set_wakeupmask`, `exynos_cpu_set_boot_vector`, `exynos_aftr_finisher`, `exynos_enter_aftr`, and 5 more. when those symbols are referenced from other files or callback tables.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Runtime signal: suspend/resume coverage requires exercising platform low-power states, not just a successful compile.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
