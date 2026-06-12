# Research: sources/linux/arch/arm/mach-versatile/spc.c

## Purpose
- Implements the Versatile Express SPC firmware interface used for power, wakeup, interrupt, and OPP control on big.LITTLE systems.
- The main implementation entry points in this file are `cluster_is_a15, ve_spc_global_wakeup_irq, ve_spc_cpu_wakeup_irq, ve_spc_set_resume_addr, ve_spc_powerdown, standbywfi_cpu_mask, and 16 more`, which anchor the machine-specific boot or power-management sequence.

## Important APIs/Data Structures
- Key C-visible routines are `cluster_is_a15, ve_spc_global_wakeup_irq, ve_spc_cpu_wakeup_irq, ve_spc_set_resume_addr, ve_spc_powerdown, standbywfi_cpu_mask, ve_spc_cpu_in_wfi, ve_spc_get_performance, and 14 more`.
- Important structures or typed globals include `ve_spc_opp, ve_spc_drvdata, semaphore, completion, clk_spc, clk_hw, clk_ops, clk_init_data, and 2 more`.
- Important constants/macros include `SPCLOG, PERF_LVL_A15, PERF_REQ_A15, PERF_LVL_A7, PERF_REQ_A7, COMMS, COMMS_REQ, PWC_STATUS, and 32 more`.

## Control Flow
- The implementation is organized around `cluster_is_a15` and then fans out into `ve_spc_global_wakeup_irq, ve_spc_cpu_wakeup_irq, ve_spc_set_resume_addr, ve_spc_powerdown, standbywfi_cpu_mask, and 16 more` as initialization or state transitions continue.

## Dependencies
- Direct header dependencies include `linux/clk-provider.h, linux/clkdev.h, linux/cpu.h, linux/delay.h, linux/err.h, linux/interrupt.h, linux/io.h, linux/platform_device.h, and 5 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `spc.h`.

## Integration Points
- It also shares state or declarations with sibling files through `spc.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_err(SPCLOG "Invalid IRQ %d\n", irq);, pr_err(SPCLOG "IRQ %d request failed\n", irq);, and 6 more` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
