# Research: sources/linux/arch/arm/mach-versatile/platsmp-vexpress.c

## Purpose
- Supplies the Versatile Express SMP/CPU-idle path and chooses between SCU-based and MCPM/SPC-backed boot coordination.
- The main implementation entry points in this file are `vexpress_smp_init_ops, vexpress_smp_dt_prepare_cpus, vexpress_cpu_die`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `arm,cortex-a5-scu, arm,cortex-a9-scu`.

## Important APIs/Data Structures
- Key C-visible routines are `vexpress_smp_init_ops, vexpress_smp_dt_prepare_cpus, vexpress_cpu_die`.
- Important structures or typed globals include `device_node, of_device_id, smp_operations`.
- The SMP operations table exposes `.smp_prepare_cpus	= vexpress_smp_dt_prepare_cpus, .smp_secondary_init	= versatile_secondary_init, .smp_boot_secondary	= versatile_boot_secondary, .cpu_die		= vexpress_cpu_die`.

## Control Flow
- The SMP flow is split across `.smp_prepare_cpus	= vexpress_smp_dt_prepare_cpus, .smp_secondary_init	= versatile_secondary_init, .smp_boot_secondary	= versatile_boot_secondary, .cpu_die		= vexpress_cpu_die` so preparation discovers release resources first and then the secondary-CPU callbacks perform the actual wakeup or hotplug transitions.
- Device-tree matching or platform registration is anchored by `arm,cortex-a5-scu, arm,cortex-a9-scu`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/init.h, linux/errno.h, linux/smp.h, linux/io.h, linux/of_address.h, linux/vexpress.h, asm/mcpm.h, asm/smp_scu.h, and 3 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `platsmp.h, vexpress.h`.

## Integration Points
- The file integrates with the rest of the platform through DT matching against `arm,cortex-a5-scu, arm,cortex-a9-scu`.
- It also shares state or declarations with sibling files through `platsmp.h, vexpress.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `if (WARN(!cpu_node, "Missing cpu device node!"))` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
