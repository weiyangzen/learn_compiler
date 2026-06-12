# Research: sources/linux/arch/arm/mach-versatile/tc2_pm.c

## Purpose
- Implements the TC2 MCPM power-management backend, including cluster powerdown, resume addresses, and GIC CPU save/restore.
- The main implementation entry points in this file are `tc2_pm_cpu_powerup, tc2_pm_cluster_powerup, tc2_pm_cpu_powerdown_prepare, tc2_pm_cluster_powerdown_prepare, tc2_pm_cpu_cache_disable, tc2_pm_cluster_cache_disable, and 7 more`, which anchor the machine-specific boot or power-management sequence.

## Important APIs/Data Structures
- Key C-visible routines are `tc2_pm_cpu_powerup, tc2_pm_cluster_powerup, tc2_pm_cpu_powerdown_prepare, tc2_pm_cluster_powerdown_prepare, tc2_pm_cpu_cache_disable, tc2_pm_cluster_cache_disable, tc2_core_in_reset, tc2_pm_wait_for_powerdown, and 5 more`.
- Important structures or typed globals include `mcpm_platform_ops, device_node`.
- Important constants/macros include `RESET_CTRL, RESET_A15_NCORERESET(cpu), RESET_A7_NCORERESET(cpu), A15_CONF, A7_CONF, SYS_INFO, SPC_BASE, TC2_CLUSTERS, and 3 more`.

## Control Flow
- The implementation is organized around `tc2_pm_cpu_powerup` and then fans out into `tc2_pm_cluster_powerup, tc2_pm_cpu_powerdown_prepare, tc2_pm_cluster_powerdown_prepare, tc2_pm_cpu_cache_disable, tc2_pm_cluster_cache_disable, and 7 more` as initialization or state transitions continue.

## Dependencies
- Direct header dependencies include `linux/delay.h, linux/init.h, linux/io.h, linux/kernel.h, linux/of_address.h, linux/of_irq.h, linux/errno.h, linux/irqchip/arm-gic.h, and 7 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `spc.h`.

## Integration Points
- The file integrates with the rest of the platform through initcall hookup via `early_initcall(tc2_pm_init);`.
- It also shares state or declarations with sibling files through `spc.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `BUG_ON(cluster >= TC2_CLUSTERS || cpu >= TC2_MAX_CPUS_PER_CLUSTER);, BUG_ON(cluster >= TC2_CLUSTERS);, and 2 more` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
