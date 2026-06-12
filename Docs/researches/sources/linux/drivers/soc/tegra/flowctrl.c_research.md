# Research: sources/linux/drivers/soc/tegra/flowctrl.c

## Purpose
This file implements Tegra flow controller register access and CPU suspend power-gating setup for older Tegra SoCs. It maps the flow controller early, provides CSR/halt write helpers, and configures WFE/WFI power-gating behavior during CPU suspend entry and exit.

## Important APIs and Data Structures
The exported-style functions in this file include `flowctrl_read_cpu_csr()`, `flowctrl_write_cpu_csr()`, `flowctrl_write_cpu_halt()`, `flowctrl_cpu_suspend_enter()`, and `flowctrl_cpu_suspend_exit()`. Static arrays `flowctrl_offset_halt_cpu` and `flowctrl_offset_cpu_csr` map CPU IDs to register offsets. `tegra_flowctrl_base` stores the mapped MMIO base.

## Control Flow
`tegra_flowctrl_init()` runs as an early initcall, checks `soc_is_tegra()`, finds a matching flowctrl node or falls back to a hardcoded 32-bit Tegra address, and maps the resource. The platform driver later remaps the resource through devm APIs and unmaps the early mapping. Suspend entry reads the CPU CSR, clears WFE/WFI bitmaps according to chip ID, sets the appropriate WFE or WFI power-gating bit, clears event/interrupt flags, enables power gating, and pokes other CPU CSRs to clear stale flags. Suspend exit clears WFE/WFI bitmaps, disables flow-controller power gating, and clears event/interrupt flags.

## Dependencies
The implementation depends on Tegra chip ID helpers from fuse code, common Tegra machine detection, flowctrl register macros from `<soc/tegra/flowctrl.h>`, devicetree address translation, MMIO accessors, and platform driver infrastructure.

## Integration Points
Kconfig selects `SOC_TEGRA_FLOWCTRL` for several 32-bit and early 64-bit Tegra SoCs, and the parent Makefile builds this object accordingly. CPU idle or suspend code calls the flowctrl helpers to coordinate CPU power gating. The platform driver binds to `nvidia,tegra*-flowctrl` compatibles and replaces the early mapping.

## Risks
CPU ID indexes are used directly into four-entry offset arrays, so callers must only pass supported CPU IDs. Incorrect chip ID handling can select WFE versus WFI behavior incorrectly; Tegra30 specifically avoids WFI due to known hangs. Early hardcoded mapping exists only for ARM fallback, so missing devicetree nodes on other Tegra generations leave flowctrl unavailable.

## Test and Build Signals
Build coverage requires `CONFIG_SOC_TEGRA_FLOWCTRL`. Runtime signals include successful early mapping, no `Tegra flowctrl not initialised` warnings, successful platform probe remap, and stable CPU suspend/resume or CPU idle power-gating behavior on Tegra20/30/114/124/210-class systems.
