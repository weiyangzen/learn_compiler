# Research: sources/linux/arch/arm/mach-versatile/integrator_cp.c

## Purpose
- Registers the Integrator/CP DT machine and handles CP-specific mapping, MMCI status, sched_clock wiring, and DT population.
- The main implementation entry points in this file are `intcp_map_io, mmc_status, intcp_read_sched_clock, intcp_init_irq_of, intcp_init_of`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `arm,integrator-cp-syscon, arm,integrator-cp`.

## Important APIs/Data Structures
- Key C-visible routines are `intcp_map_io, mmc_status, intcp_read_sched_clock, intcp_init_irq_of, intcp_init_of`.
- Important structures or typed globals include `regmap, map_desc, mmci_platform_data, of_dev_auxdata, of_device_id, device_node`.
- Important constants/macros include `CM_COUNTER_OFFSET`.

## Control Flow
- Boot reaches this file through the machine descriptor, which registers `.reserve	= integrator_reserve, .map_io		= intcp_map_io, .init_irq	= intcp_init_irq_of, .init_machine	= intcp_init_of, .dt_compat      = intcp_dt_board_compat` for the ARM machine lifecycle.
- The implementation is organized around `intcp_map_io` and then fans out into `mmc_status, intcp_read_sched_clock, intcp_init_irq_of, intcp_init_of` as initialization or state transitions continue.
- Device-tree matching or platform registration is anchored by `arm,integrator-cp-syscon, arm,integrator-cp`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/kernel.h, linux/amba/mmci.h, linux/io.h, linux/irqchip.h, linux/of_irq.h, linux/of_address.h, linux/of_platform.h, linux/sched_clock.h, and 7 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `integrator-hardware.h, integrator-cm.h, integrator.h`.

## Integration Points
- The file integrates with the rest of the platform through machine registration via `DT_MACHINE_START(INTEGRATOR_CP_DT, "ARM Integrator/CP (Device Tree)")`, DT matching against `arm,integrator-cp-syscon, arm,integrator-cp`.
- It also shares state or declarations with sibling files through `integrator-hardware.h, integrator-cm.h, integrator.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
