# Research: sources/linux/arch/arm/mach-sunxi/platsmp.c

## Purpose
- Implements the platform SMP bring-up path and any CPU hotplug callbacks registered for the machine.
- The main implementation entry points in this file are `sun6i_smp_prepare_cpus, sun6i_smp_boot_secondary, sun8i_smp_prepare_cpus, sun8i_smp_boot_secondary`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `allwinner,sun6i-a31-prcm, allwinner,sun6i-a31, allwinner,sun8i-a23-prcm, allwinner,sun8i-a23`.

## Important APIs/Data Structures
- Key C-visible routines are `sun6i_smp_prepare_cpus, sun6i_smp_boot_secondary, sun8i_smp_prepare_cpus, sun8i_smp_boot_secondary`.
- Important structures or typed globals include `device_node, smp_operations`.
- Important constants/macros include `CPUCFG_CPU_PWR_CLAMP_STATUS_REG(cpu), CPUCFG_CPU_RST_CTRL_REG(cpu), CPUCFG_CPU_CTRL_REG(cpu), CPUCFG_CPU_STATUS_REG(cpu), CPUCFG_GEN_CTRL_REG, CPUCFG_PRIVATE0_REG, CPUCFG_PRIVATE1_REG, CPUCFG_DBG_CTL0_REG, and 3 more`.

## Control Flow
- The SMP flow is split across `.smp_prepare_cpus	= sun6i_smp_prepare_cpus, .smp_boot_secondary	= sun6i_smp_boot_secondary, .smp_prepare_cpus	= sun8i_smp_prepare_cpus, .smp_boot_secondary	= sun8i_smp_boot_secondary` so preparation discovers release resources first and then the secondary-CPU callbacks perform the actual wakeup or hotplug transitions.
- Device-tree matching or platform registration is anchored by `allwinner,sun6i-a31-prcm, allwinner,sun6i-a31, allwinner,sun8i-a23-prcm, allwinner,sun8i-a23`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/delay.h, linux/init.h, linux/io.h, linux/memory.h, linux/of.h, linux/of_address.h, linux/smp.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.

## Integration Points
- The file integrates with the rest of the platform through machine registration via `CPU_METHOD_OF_DECLARE(sun6i_a31_smp, "allwinner,sun6i-a31", &sun6i_smp_ops);, CPU_METHOD_OF_DECLARE(sun8i_a23_smp, "allwinner,sun8i-a23", &sun8i_smp_ops);`, DT matching against `allwinner,sun6i-a31-prcm, allwinner,sun6i-a31, allwinner,sun8i-a23-prcm, allwinner,sun8i-a23`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_err("Missing A31 PRCM node in the device tree\n");, pr_err("Couldn't map A31 PRCM registers\n");, and 6 more` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
