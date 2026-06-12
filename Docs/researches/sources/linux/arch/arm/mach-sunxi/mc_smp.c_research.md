# Research: sources/linux/arch/arm/mach-sunxi/mc_smp.c

## Purpose
- Implements the more complex multi-cluster sunxi SMP, hotplug, and suspend plumbing around CPUCFG, PRCM, SRAM, and CCI state.
- The main implementation entry points in this file are `sunxi_core_is_cortex_a15, sunxi_cpu_power_switch_set, sunxi_cpu0_hotplug_support_set, sunxi_cpu_powerup, sunxi_cluster_powerup, sunxi_cluster_cache_disable_without_axi, and 16 more`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `arm,cortex-a15`.

## Important APIs/Data Structures
- Key C-visible routines are `sunxi_core_is_cortex_a15, sunxi_cpu_power_switch_set, sunxi_cpu0_hotplug_support_set, sunxi_cpu_powerup, sunxi_cluster_powerup, sunxi_cluster_cache_disable_without_axi, sunxi_mc_smp_cluster_is_down, sunxi_mc_smp_secondary_init, and 14 more`.
- Important structures or typed globals include `device_node, smp_operations, sunxi_mc_smp_nodes, sunxi_mc_smp_data, resource`.
- Important constants/macros include `SUNXI_CPUS_PER_CLUSTER, SUNXI_NR_CLUSTERS, POLL_USEC, TIMEOUT_USEC, CPUCFG_CX_CTRL_REG0(c), CPUCFG_CX_CTRL_REG0_L1_RST_DISABLE(n), CPUCFG_CX_CTRL_REG0_L1_RST_DISABLE_ALL, CPUCFG_CX_CTRL_REG0_L2_RST_DISABLE_A7, and 31 more`.

## Control Flow
- The SMP flow is split across `.smp_secondary_init	= sunxi_mc_smp_secondary_init, .smp_boot_secondary	= sunxi_mc_smp_boot_secondary, .cpu_die		= sunxi_mc_smp_cpu_die, .cpu_kill		= sunxi_mc_smp_cpu_kill, .cpu_can_disable	= sunxi_mc_smp_cpu_can_disable` so preparation discovers release resources first and then the secondary-CPU callbacks perform the actual wakeup or hotplug transitions.
- Device-tree matching or platform registration is anchored by `arm,cortex-a15`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/arm-cci.h, linux/cpu_pm.h, linux/delay.h, linux/io.h, linux/iopoll.h, linux/irqchip/arm-gic.h, linux/of.h, linux/of_address.h, and 7 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.

## Integration Points
- The file integrates with the rest of the platform through initcall hookup via `early_initcall(sunxi_mc_smp_init);`, DT matching against `arm,cortex-a15`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_err("%s: Couldn't get CPU cluster %u core %u device node\n",, pr_err("Cluster %d CPU%d boots multiple times\n",, and 12 more` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
