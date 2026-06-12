# Research: sources/linux/arch/microblaze/kernel/irq.c

## Purpose
Bridges low-level interrupt entry code to the generic Linux IRQ core for MicroBlaze.

## Important APIs/Data Structures
Exports `do_IRQ(struct pt_regs *regs)` as the main interrupt entry point and `init_IRQ()` for boot-time IRQ controller discovery. It uses `set_irq_regs()`, `irq_enter()`, `handle_arch_irq()`, and `irq_exit()`.

## Control Flow
`do_IRQ()` swaps in the current register frame, marks hard IRQ tracing off, enters IRQ context, dispatches the interrupt through the architecture handler chain, exits IRQ context, restores the previous register frame, and marks tracing back on. `init_IRQ()` is intentionally thin and delegates full device-tree traversal to `irqchip_init()`.

## Dependencies
Depends on generic IRQ, hardirq, tracing, and OF IRQ-chip infrastructure.

## Integration Points
Assembly entry code in `entry.S` reaches `do_IRQ()`. IRQ controller drivers register the `handle_arch_irq()` path via the generic irqchip setup.

## Risks
The file assumes the low-level assembly established a valid `pt_regs` frame. Any mis-ordering in trace state or IRQ state would corrupt lockdep/tracing rather than device-specific behavior.

## Test/Build Signals
Runtime signals are generic IRQ dispatch and tracing behavior; build signal is its placement in the MicroBlaze kernel object set.
