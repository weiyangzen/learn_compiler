# Research: sources/linux/arch/arm/mach-zynq/common.c

## Purpose
- Owns the Zynq machine descriptor, early mapping, IRQ setup, timer init, cpuidle registration, and SoC identification.
- The main implementation entry points in this file are `zynq_memory_init, zynq_get_revision, zynq_init_late, zynq_init_machine, zynq_timer_init, zynq_scu_map_io, and 2 more`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `xlnx,zynq-7000`.

## Important APIs/Data Structures
- Key C-visible routines are `zynq_memory_init, zynq_get_revision, zynq_init_late, zynq_init_machine, zynq_timer_init, zynq_scu_map_io, zynq_map_io, zynq_irq_init`.
- Important structures or typed globals include `platform_device, device_node, soc_device_attribute, soc_device, device, map_desc`.
- Important constants/macros include `ZYNQ_DEVCFG_MCTRL, ZYNQ_DEVCFG_PS_VERSION_SHIFT, ZYNQ_DEVCFG_PS_VERSION_MASK`.

## Control Flow
- Boot reaches this file through the machine descriptor, which registers `.l2c_aux_val    = 0x00400000, .l2c_aux_mask	= 0xffbfffff, .smp		= smp_ops(zynq_smp_ops), .map_io		= zynq_map_io, .init_irq	= zynq_irq_init, .init_machine	= zynq_init_machine, and 4 more` for the ARM machine lifecycle.
- The implementation is organized around `zynq_memory_init` and then fans out into `zynq_get_revision, zynq_init_late, zynq_init_machine, zynq_timer_init, zynq_scu_map_io, and 2 more` as initialization or state transitions continue.
- Device-tree matching or platform registration is anchored by `xlnx,zynq-7000`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/init.h, linux/io.h, linux/kernel.h, linux/cpumask.h, linux/platform_device.h, linux/clk.h, linux/clk/zynq.h, linux/clocksource.h, and 20 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `common.h`.

## Integration Points
- The file integrates with the rest of the platform through machine registration via `DT_MACHINE_START(XILINX_EP107, "Xilinx Zynq Platform")`, DT matching against `xlnx,zynq-7000`.
- It also shares state or declarations with sibling files through `common.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_err("%s: no devcfg node found\n", __func__);, pr_err("%s: Unable to map I/O memory\n", __func__);, and 1 more` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
