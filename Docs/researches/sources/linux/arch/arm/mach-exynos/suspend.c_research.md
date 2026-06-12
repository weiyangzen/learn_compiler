# Research: sources/linux/arch/arm/mach-exynos/suspend.c

## Purpose
This source file implements SMP and CPU lifecycle support for `mach-exynos`, including secondary CPU release, power sequencing, or hotplug behavior.

## Important APIs/Data Structures
Primary routines: `exynos_read_eint_wakeup_mask`, `exynos_irq_set_wake`, `exynos_cpu_do_idle`, `exynos_flush_cache_all`, `exynos_cpu_suspend`, `exynos3250_cpu_suspend`, `exynos5420_cpu_suspend`, `exynos_pm_set_wakeup_mask`, `exynos_pm_enter_sleep_mode`, `exynos_pm_prepare`, and 12 more..
Named data structures: `exynos_wkup_irq`, `exynos_pm_data`, `exynos_pm_state`, `irq_fwspec`, `device_node`, `irq_domain`.
Notable constants/macros: `REG_TABLE_END`, `EXYNOS5420_CPU_STATE`, `EXYNOS_PMU_IRQ`.

## Control Flow
The main path prepares shared CPU state, writes a boot vector or power-control registers, issues a wake/reset event, and waits for a secondary core handshake. Hotplug paths mirror this with cache flushes, WFI, and power-state polling.

## Dependencies
Direct code dependencies: `linux/init.h`, `linux/suspend.h`, `linux/syscore_ops.h`, `linux/cpu_pm.h`, `linux/io.h`, `linux/irq.h`, `linux/irqchip.h`, `linux/irqdomain.h`, `linux/of_address.h`, `linux/err.h`, `linux/regulator/machine.h`, `linux/soc/samsung/exynos-pmu.h`, and 9 more..
The file also depends on generic ARM machine infrastructure and sibling `mach-exynos` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `exynos_read_eint_wakeup_mask`, `exynos_irq_set_wake`, `exynos_cpu_do_idle`, `exynos_flush_cache_all`, `exynos_cpu_suspend`, `exynos3250_cpu_suspend`, `exynos5420_cpu_suspend`, `exynos_pm_set_wakeup_mask`, and 14 more. when those symbols are referenced from other files or callback tables.
Device-tree integration is explicit through OF helpers, device-node lookups, or compatible-table declarations.
Interrupt integration reaches Linux irqchip/irqdomain layers rather than standalone board code.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.
- IRQ numbering and domain mapping bugs can surface as missing interrupts or wake events rather than obvious crashes.

## Test/Build Signals
Runtime signal: suspend/resume coverage requires exercising platform low-power states, not just a successful compile.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
