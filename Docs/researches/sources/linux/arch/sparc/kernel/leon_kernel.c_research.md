# Research: sources/linux/arch/sparc/kernel/leon_kernel.c

## Purpose
This file provides the core LEON interrupt-controller and timer integration for SPARC32 LEON systems. It wires the IRQMP controller into Linux IRQ flow handling, discovers timer/interrupt resources from the Open Firmware tree, and populates the `sparc_config` hooks used by the rest of the architecture code.

## Important APIs and Data Structures
- Global hardware mappings: `leon3_irqctrl_regs`, `leon3_gptimer_regs`, `amba_system_id`, and timer IRQ metadata.
- IRQ chip operations: `leon_unmask_irq()`, `leon_mask_irq()`, `leon_startup_irq()`, `leon_shutdown_irq()`, `leon_eoi_irq()`, and `leon_set_affinity()`.
- IRQ creation helpers: `leon_build_device_irq()` and `leon_update_virq_handling()`.
- Timer setup: `leon_init_timers()`, `leon_cycles_offset()`, `leon_clear_clock_irq()`, and `leon_load_profile_irq()`.
- Arch entry point: `leon_init_IRQ()`.

## Control Flow
`leon_init_IRQ()` does not probe hardware itself; it installs LEON-specific function pointers into `sparc_config`. Later, `leon_init_timers()` walks `/ambapp0` in the device tree, finds IRQMP and GPTIMER nodes, derives `amba_system_id`, configures timer reload and pending-bit behavior, masks all boot-CPU IRQs, optionally enables the extended IRQ controller, and requests the timer interrupt.

Interrupt delivery flows through the `leon_irq` chip. Mask/unmask and affinity updates program per-CPU IRQ mask registers under `leon_irq_lock`. `leon_build_device_irq()` allocates Linux virqs and binds them to a chosen flow handler, allowing callers to distinguish edge, level/fasteoi, and percpu styles. `leon_handle_ext_irq()` is the second-level handler for the optional extended IRQ controller.

## Dependencies
- Open Firmware lookup via `of_find_node_*` and properties such as `systemid`, `reg`, `interrupts`, and `ampopts`.
- LEON register bypass access macros from `<asm/leon.h>` and `<asm/leon_amba.h>`.
- Generic IRQ, clocksource, and clockevent layers.
- Local SPARC support in `irq.h`, `kernel.h`, and trap/cache helpers.

## Integration Points
- Used by LEON PCI host drivers to rewrite virq handling with `leon_update_virq_handling()`.
- Supplies `sparc_config.build_device_irq`, `init_timers`, and clock hooks used elsewhere in the architecture.
- Couples to SMP code through the optional percpu timer IRQ path and CPU affinity handling.

## Risks
- Probe logic assumes specific OF node names and resource shapes; incorrect firmware description leads to `BUG()`/halt.
- Shared timer-IRQ configurations are explicitly warned about because using additional timers on the same core may fail.
- IRQ mask programming is global and low level; a wrong mask or wrong CPU selection can break interrupt routing system-wide.

## Test/Build Signals
- No explicit initcall in this file; activation depends on higher-level SPARC arch selection calling `leon_init_IRQ()`.
- `CONFIG_SMP` changes timer IRQ registration and enables affinity/percpu behavior.
- Practical verification signals are successful discovery of `/ambapp0`, timer IRQ attachment, and visible `sparc_config` hook usage.
