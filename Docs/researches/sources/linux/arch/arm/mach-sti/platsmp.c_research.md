# Research: sources/linux/arch/arm/mach-sti/platsmp.c

## Purpose
- Implements the platform SMP bring-up path and any CPU hotplug callbacks registered for the machine.
- The main implementation entry points in this file are `sti_boot_secondary, sti_smp_prepare_cpus`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `arm,cortex-a9-scu`.

## Important APIs/Data Structures
- Key C-visible routines are `sti_boot_secondary, sti_smp_prepare_cpus`.
- Important structures or typed globals include `device_node, smp_operations`.
- The SMP operations table exposes `.smp_prepare_cpus	= sti_smp_prepare_cpus, .smp_boot_secondary	= sti_boot_secondary`.

## Control Flow
- The SMP flow is split across `.smp_prepare_cpus	= sti_smp_prepare_cpus, .smp_boot_secondary	= sti_boot_secondary` so preparation discovers release resources first and then the secondary-CPU callbacks perform the actual wakeup or hotplug transitions.
- Device-tree matching or platform registration is anchored by `arm,cortex-a9-scu`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/init.h, linux/errno.h, linux/delay.h, linux/smp.h, linux/io.h, linux/of.h, linux/of_address.h, linux/memblock.h, and 4 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `smp.h`.

## Integration Points
- The file integrates with the rest of the platform through DT matching against `arm,cortex-a9-scu`.
- It also shares state or declarations with sibling files through `smp.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_err("CPU %d: missing or invalid cpu-release-addr "` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
