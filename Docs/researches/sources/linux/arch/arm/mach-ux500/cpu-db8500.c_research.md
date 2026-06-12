# Research: sources/linux/arch/arm/mach-ux500/cpu-db8500.c

## Purpose
- Bootstraps the DB8500/Ux500 DT machine, IRQ domain, PM handoff, L2 cache behavior, and PRCMU-backed restart path.
- The main implementation entry points in this file are `ux500_l2x0_unlock, ux500_l2c310_write_sec, ux500_init_irq, ux500_restart, u8500_init_machine`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `st-ericsson,u8500, st-ericsson,u9500`.

## Important APIs/Data Structures
- Key C-visible routines are `ux500_l2x0_unlock, ux500_l2c310_write_sec, ux500_init_irq, ux500_restart, u8500_init_machine`.
- Important structures or typed globals include `device_node, resource, of_device_id`.
- The machine descriptor wires `.l2c_aux_val    = 0, .l2c_aux_mask	= ~0, .init_irq	= ux500_init_irq, .init_machine	= u8500_init_machine, .dt_compat      = stericsson_dt_platform_compat, .restart        = ux500_restart`.

## Control Flow
- Boot reaches this file through the machine descriptor, which registers `.l2c_aux_val    = 0, .l2c_aux_mask	= ~0, .init_irq	= ux500_init_irq, .init_machine	= u8500_init_machine, .dt_compat      = stericsson_dt_platform_compat, .restart        = ux500_restart` for the ARM machine lifecycle.
- The implementation is organized around `ux500_l2x0_unlock` and then fans out into `ux500_l2c310_write_sec, ux500_init_irq, ux500_restart, u8500_init_machine` as initialization or state transitions continue.
- Device-tree matching or platform registration is anchored by `st-ericsson,u8500, st-ericsson,u9500`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/types.h, linux/init.h, linux/device.h, linux/amba/bus.h, linux/interrupt.h, linux/irq.h, linux/irqchip.h, linux/irqchip/arm-gic.h, and 12 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.

## Integration Points
- The file integrates with the rest of the platform through machine registration via `DT_MACHINE_START(U8500_DT, "ST-Ericsson Ux5x0 platform (Device Tree Support)")`, DT matching against `st-ericsson,u8500, st-ericsson,u9500`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_err("could not find PRCMU base resource\n");` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
