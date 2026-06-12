# Research: sources/linux/arch/arm/mach-bcm/platsmp-brcmstb.c

## Purpose
This source file implements SMP and CPU lifecycle support for `mach-bcm`, including secondary CPU release, power sequencing, or hotplug behavior.

## Important APIs/Data Structures
Primary routines: `per_cpu_sw_state_rd`, `per_cpu_sw_state_wr`, `pwr_ctrl_rd`, `pwr_ctrl_set`, `pwr_ctrl_clr`, `pwr_ctrl_wait_tmout`, `cpu_rst_cfg_set`, `cpu_set_boot_addr`, `brcmstb_cpu_boot`, `brcmstb_cpu_power_on`, and 7 more..
Named data structures: `device_node`.
Notable constants/macros: `POLL_TMOUT_MS`.

## Control Flow
The main path prepares shared CPU state, writes a boot vector or power-control registers, issues a wake/reset event, and waits for a secondary core handshake. Hotplug paths mirror this with cache flushes, WFI, and power-state polling.

## Dependencies
Direct code dependencies: `linux/delay.h`, `linux/errno.h`, `linux/init.h`, `linux/io.h`, `linux/jiffies.h`, `linux/of.h`, `linux/of_address.h`, `linux/printk.h`, `linux/regmap.h`, `linux/smp.h`, `linux/mfd/syscon.h`, `asm/cacheflush.h`, and 3 more..
The file also depends on generic ARM machine infrastructure and sibling `mach-bcm` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `per_cpu_sw_state_rd`, `per_cpu_sw_state_wr`, `pwr_ctrl_rd`, `pwr_ctrl_set`, `pwr_ctrl_clr`, `pwr_ctrl_wait_tmout`, `cpu_rst_cfg_set`, `cpu_set_boot_addr`, and 9 more. when those symbols are referenced from other files or callback tables.
Device-tree integration is explicit through OF helpers, device-node lookups, or compatible-table declarations.

## Risks
- Register offsets and MMIO sequencing must stay aligned with the hardware manual; mistakes usually fail at boot time and are difficult to debug.
- CPU bring-up and hotplug code is race-prone because it depends on barriers, cache coherency, boot vectors, and timeout-based handshakes across cores.
- Suspend paths are brittle because resume requires exact save/restore ordering across PMU, cache, firmware, and wake-up state.

## Test/Build Signals
Runtime signal: SMP validation requires booting with multiple CPUs online and, where applicable, exercising CPU hotplug paths.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
