# Research: sources/linux/arch/arm/mach-ux500/pm.c

## Purpose
- Bridges the DB8500 PRCMU and the ARM GIC so suspend logic can monitor interrupt and WFI state safely.
- The main implementation entry points in this file are `prcmu_gic_decouple, prcmu_gic_recouple, prcmu_gic_pending_irq, prcmu_pending_irq, prcmu_is_cpu_in_wfi, prcmu_copy_gic_settings, and 3 more`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `arm,cortex-a9-gic`.

## Important APIs/Data Structures
- Key C-visible routines are `prcmu_gic_decouple, prcmu_gic_recouple, prcmu_gic_pending_irq, prcmu_pending_irq, prcmu_is_cpu_in_wfi, prcmu_copy_gic_settings, ux500_suspend_enter, ux500_suspend_valid, and 1 more`.
- Important structures or typed globals include `platform_suspend_ops, device_node`.
- Important constants/macros include `PRCM_ARM_WFI_STANDBY, PRCM_ARM_WFI_STANDBY_WFI0, PRCM_ARM_WFI_STANDBY_WFI1, PRCM_IOCR, PRCM_IOCR_IOFORCE, PRCM_A9_MASK_REQ, PRCM_A9_MASK_REQ_PRCM_A9_MASK_REQ, PRCM_A9_MASK_ACK, and 11 more`.

## Control Flow
- The low-power flow is callback-driven through `.enter	      = ux500_suspend_enter, .valid	      = ux500_suspend_valid`.
- Device-tree matching or platform registration is anchored by `arm,cortex-a9-gic`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/kernel.h, linux/irqchip/arm-gic.h, linux/delay.h, linux/io.h, linux/suspend.h, linux/platform_data/arm-ux500-pm.h, linux/of.h, linux/of_address.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.

## Integration Points
- The file integrates with the rest of the platform through DT matching against `arm,cortex-a9-gic`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_err("could not remap PRCMU for PM functions\n");, pr_err("could not remap GIC dist base for PM functions\n");` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
