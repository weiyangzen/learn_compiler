# Research: sources/linux/arch/arm/mach-exynos/firmware.c

## Purpose
This source file implements SMP and CPU lifecycle support for `mach-exynos`, including secondary CPU release, power sequencing, or hotplug behavior.

## Important APIs/Data Structures
Primary routines: `exynos_save_cp15`, `exynos_do_idle`, `exynos_cpu_boot`, `exynos_set_cpu_boot_addr`, `exynos_get_cpu_boot_addr`, `exynos_cpu_suspend`, `exynos_suspend`, `exynos_resume`, `exynos_l2_write_sec`, `exynos_l2_configure`, and 4 more..
Named data structures: `device_node`.
Notable constants/macros: `EXYNOS_BOOT_ADDR`, `EXYNOS_BOOT_FLAG`, `REG_CPU_STATE_ADDR`, `BOOT_MODE_MASK`.

## Control Flow
The main path prepares shared CPU state, writes a boot vector or power-control registers, issues a wake/reset event, and waits for a secondary core handshake. Hotplug paths mirror this with cache flushes, WFI, and power-state polling.

## Dependencies
Direct code dependencies: `linux/kernel.h`, `linux/io.h`, `linux/init.h`, `linux/of.h`, `linux/of_address.h`, `asm/cacheflush.h`, `asm/cputype.h`, `asm/firmware.h`, `asm/hardware/cache-l2x0.h`, `asm/suspend.h`, `common.h`, `smc.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach-exynos` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `exynos_save_cp15`, `exynos_do_idle`, `exynos_cpu_boot`, `exynos_set_cpu_boot_addr`, `exynos_get_cpu_boot_addr`, `exynos_cpu_suspend`, `exynos_suspend`, `exynos_resume`, and 6 more. when those symbols are referenced from other files or callback tables.
Device-tree integration is explicit through OF helpers, device-node lookups, or compatible-table declarations.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.

## Test/Build Signals
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
