# Research: sources/linux/arch/arm/mach-zynq/platsmp.c

## Purpose
- Implements Zynq SMP startup through the SLCR and a trampoline copied to address zero, with optional hotplug support.
- The main implementation entry points in this file are `zynq_cpun_start, zynq_boot_secondary, zynq_smp_init_cpus, zynq_smp_prepare_cpus, zynq_secondary_init, zynq_cpu_kill, and 1 more`, which anchor the machine-specific boot or power-management sequence.

## Important APIs/Data Structures
- Key C-visible routines are `zynq_cpun_start, zynq_boot_secondary, zynq_smp_init_cpus, zynq_smp_prepare_cpus, zynq_secondary_init, zynq_cpu_kill, zynq_cpu_die`.
- Important structures or typed globals include `smp_operations`.
- The SMP operations table exposes `.smp_init_cpus		= zynq_smp_init_cpus, .smp_prepare_cpus	= zynq_smp_prepare_cpus, .smp_boot_secondary	= zynq_boot_secondary, .smp_secondary_init	= zynq_secondary_init, .cpu_die		= zynq_cpu_die, .cpu_kill		= zynq_cpu_kill`.

## Control Flow
- The SMP flow is split across `.smp_init_cpus		= zynq_smp_init_cpus, .smp_prepare_cpus	= zynq_smp_prepare_cpus, .smp_boot_secondary	= zynq_boot_secondary, .smp_secondary_init	= zynq_secondary_init, .cpu_die		= zynq_cpu_die, .cpu_kill		= zynq_cpu_kill` so preparation discovers release resources first and then the secondary-CPU callbacks perform the actual wakeup or hotplug transitions.

## Dependencies
- Direct header dependencies include `linux/export.h, linux/jiffies.h, linux/init.h, linux/io.h, asm/cacheflush.h, asm/smp_plat.h, asm/smp_scu.h, linux/irqchip/arm-gic.h, and 1 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `common.h`.

## Integration Points
- The file integrates with the rest of the platform through symbol export via `zynq_cpun_start`.
- It also shares state or declarations with sibling files through `common.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_warn("BOOTUP jump vectors not accessible\n");, pr_warn("Can't start CPU%d: Wrong starting address %x\n", cpu, address);` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
