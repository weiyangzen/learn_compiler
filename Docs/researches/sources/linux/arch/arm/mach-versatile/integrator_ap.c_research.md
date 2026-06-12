# Research: sources/linux/arch/arm/mach-versatile/integrator_ap.c

## Purpose
- Registers the Integrator/AP DT machine and handles AP-specific mapping, IRQ preservation, UART modem-control quirks, and DT population.
- The main implementation entry points in this file are `ap_map_io, irq_suspend, irq_resume, irq_syscore_init, integrator_uart_set_mctrl, ap_init_irq_of, and 1 more`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `arm,integrator-ap-syscon, arm,integrator-ap`.

## Important APIs/Data Structures
- Key C-visible routines are `ap_map_io, irq_suspend, irq_resume, irq_syscore_init, integrator_uart_set_mctrl, ap_init_irq_of, ap_init_of`.
- Important structures or typed globals include `regmap, map_desc, syscore_ops, syscore, amba_pl010_data, of_dev_auxdata, of_device_id, device_node`.
- Important constants/macros include `VA_IC_BASE, irq_suspend, irq_resume`.

## Control Flow
- Boot reaches this file through the machine descriptor, which registers `.reserve	= integrator_reserve, .map_io		= ap_map_io, .init_irq	= ap_init_irq_of, .init_machine	= ap_init_of, .dt_compat      = ap_dt_board_compat` for the ARM machine lifecycle.
- The implementation is organized around `ap_map_io` and then fans out into `irq_suspend, irq_resume, irq_syscore_init, integrator_uart_set_mctrl, ap_init_irq_of, and 1 more` as initialization or state transitions continue.
- Device-tree matching or platform registration is anchored by `arm,integrator-ap-syscon, arm,integrator-ap`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/kernel.h, linux/init.h, linux/syscore_ops.h, linux/amba/bus.h, linux/io.h, linux/irqchip.h, linux/of_irq.h, linux/of_address.h, and 10 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `integrator-hardware.h, integrator-cm.h, integrator.h`.

## Integration Points
- The file integrates with the rest of the platform through machine registration via `DT_MACHINE_START(INTEGRATOR_AP_DT, "ARM Integrator/AP (Device Tree)")`, DT matching against `arm,integrator-ap-syscon, arm,integrator-ap`.
- It also shares state or declarations with sibling files through `integrator-hardware.h, integrator-cm.h, integrator.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_err("MODEM: unable to write PL010 UART CTRLS\n");, pr_err("MODEM: unable to write PL010 UART CRTLC\n");` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
