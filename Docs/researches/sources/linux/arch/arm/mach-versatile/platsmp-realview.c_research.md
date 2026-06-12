# Research: sources/linux/arch/arm/mach-versatile/platsmp-realview.c

## Purpose
- Supplies the RealView-specific SMP bring-up path using SCU discovery and syscon release registers.
- The main implementation entry points in this file are `realview_smp_prepare_cpus, realview_cpu_die`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `arm,arm11mp-scu, arm,cortex-a9-scu, arm,cortex-a5-scu, arm,core-module-integrator, arm,realview-eb-syscon, and 1 more`.

## Important APIs/Data Structures
- Key C-visible routines are `realview_smp_prepare_cpus, realview_cpu_die`.
- Important structures or typed globals include `of_device_id, device_node, regmap, smp_operations`.
- Important constants/macros include `REALVIEW_SYS_FLAGSSET_OFFSET`.

## Control Flow
- The SMP flow is split across `.smp_prepare_cpus	= realview_smp_prepare_cpus, .smp_secondary_init	= versatile_secondary_init, .smp_boot_secondary	= versatile_boot_secondary, .cpu_die		= realview_cpu_die` so preparation discovers release resources first and then the secondary-CPU callbacks perform the actual wakeup or hotplug transitions.
- Device-tree matching or platform registration is anchored by `arm,arm11mp-scu, arm,cortex-a9-scu, arm,cortex-a5-scu, arm,core-module-integrator, arm,realview-eb-syscon, and 1 more`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/smp.h, linux/io.h, linux/of.h, linux/of_address.h, linux/regmap.h, linux/mfd/syscon.h, asm/cacheflush.h, asm/smp_plat.h, and 2 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `platsmp.h`.

## Integration Points
- The file integrates with the rest of the platform through machine registration via `CPU_METHOD_OF_DECLARE(realview_smp, "arm,realview-smp", &realview_dt_smp_ops);`, DT matching against `arm,arm11mp-scu, arm,cortex-a9-scu, arm,cortex-a5-scu, arm,core-module-integrator, arm,realview-eb-syscon, and 1 more`.
- It also shares state or declarations with sibling files through `platsmp.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_err("PLATSMP: No SCU base address\n");, pr_err("PLATSMP: No SCU remap\n");, and 2 more` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
