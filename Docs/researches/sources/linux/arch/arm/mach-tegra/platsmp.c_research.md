# Research: sources/linux/arch/arm/mach-tegra/platsmp.c

## Purpose
- Implements Tegra secondary CPU bring-up, with different reset and power-gate sequences for Tegra20, Tegra30, and later A15 parts.
- The main implementation entry points in this file are `tegra_secondary_init, tegra20_boot_secondary, tegra30_boot_secondary, tegra114_boot_secondary, tegra_boot_secondary, tegra_smp_prepare_cpus`, which anchor the machine-specific boot or power-management sequence.

## Important APIs/Data Structures
- Key C-visible routines are `tegra_secondary_init, tegra20_boot_secondary, tegra30_boot_secondary, tegra114_boot_secondary, tegra_boot_secondary, tegra_smp_prepare_cpus`.
- Important structures or typed globals include `smp_operations`.
- The SMP operations table exposes `.smp_prepare_cpus	= tegra_smp_prepare_cpus, .smp_secondary_init	= tegra_secondary_init, .smp_boot_secondary	= tegra_boot_secondary, .cpu_kill		= tegra_cpu_kill, .cpu_die		= tegra_cpu_die`.

## Control Flow
- The SMP flow is split across `.smp_prepare_cpus	= tegra_smp_prepare_cpus, .smp_secondary_init	= tegra_secondary_init, .smp_boot_secondary	= tegra_boot_secondary, .cpu_kill		= tegra_cpu_kill, .cpu_die		= tegra_cpu_die` so preparation discovers release resources first and then the secondary-CPU callbacks perform the actual wakeup or hotplug transitions.

## Dependencies
- Direct header dependencies include `linux/clk/tegra.h, linux/delay.h, linux/device.h, linux/errno.h, linux/init.h, linux/io.h, linux/jiffies.h, linux/smp.h, and 10 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `common.h, iomap.h, reset.h`.

## Integration Points
- It also shares state or declarations with sibling files through `common.h, iomap.h, reset.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
