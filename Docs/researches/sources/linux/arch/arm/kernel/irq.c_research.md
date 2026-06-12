# Research: sources/linux/arch/arm/kernel/irq.c

## Purpose
Implements common ARM IRQ setup, optional per-CPU IRQ stack allocation, IRQ dispatch from low-level entry code, and architecture-specific interrupt reporting.

## Important APIs/Data Structures
Exports `do_softirq_own_stack`, `arch_show_interrupts`, `handle_IRQ`, `init_IRQ`, and `arch_probe_nr_irqs`. Uses per-CPU `irq_stack_ptr`, `irq_err_count`, `machine_desc->init_irq`, and `struct irq_desc`.

## Control Flow
If `CONFIG_IRQSTACKS` is enabled, `init_irq_stacks()` allocates one IRQ stack per CPU. `init_IRQ()` then initializes stacks, chooses DT `irqchip_init()` or legacy `machine_desc->init_irq()`, and may configure L2 cache controller support from machine descriptor data before calling `uniphier_cache_init()`. Runtime interrupt entry calls `handle_IRQ()`, which resolves an `irq_desc` or falls back to `ack_bad_irq()`.

## Dependencies
Depends on generic IRQ core, optional OF irqchip initialization, per-machine descriptor hooks, softirq stack helpers, and outer-cache support.

## Integration Points
This file bridges low-level exception entry with the generic interrupt subsystem and board-specific interrupt-controller initialization.

## Risks
Incorrect IRQ number validation, stack setup, or cache-controller side effects can destabilize all interrupt handling. The code also mixes DT and legacy board initialization paths.

## Test/Build Signals
Boot-time interrupt-controller initialization and `/proc/interrupts` output are the key signals. Bad IRQs increment `irq_err_count` and surface in `arch_show_interrupts()`.
