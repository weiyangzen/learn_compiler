# Research: sources/linux/arch/sh/kernel/cpu/sh4a/intc-shx3.c

## Purpose
Supplies the shared interrupt-controller glue for SH-X3 CPUs, with optional interrupt balancing helpers and a boot-time registration call for the user interrupt mask register block.

## Important APIs/Data Structures
- `INTACK`, `INTACKCLR`, and `INTC_USERIMASK` are the relevant controller register addresses.
- Under `CONFIG_INTC_BALANCING`, `irq_lookup()` inspects `INTACK` to decide whether a pending interrupt should be claimed and `irq_finish()` acknowledges the processed event by writing `irq2evt(irq)` to `INTACKCLR`.
- `shx3_irq_setup()` calls `register_intc_userimask()` so the generic SH interrupt layer knows where the user mask register lives.

## Control Flow
During boot, `arch_initcall(shx3_irq_setup)` registers the user interrupt mask address. If interrupt balancing is enabled, later interrupt routing code uses `irq_lookup()` to filter claims and `irq_finish()` to clear accepted interrupts after handling.

## Dependencies
Depends on the SH interrupt framework for `register_intc_userimask()`, `irq2evt()`, and `NO_IRQ_IGNORE`, plus raw MMIO access through `__raw_readl()` / `__raw_writel()`.

## Integration Points
Integrates with generic SH INTC balancing support and with whatever higher-level controller description uses the user mask register. The balancing callbacks are only compiled in when `CONFIG_INTC_BALANCING` is enabled.

## Risks
The file assumes a very small and fixed hardware contract: bit 0 of `INTACK` indicates whether the incoming IRQ should be honored, and the clear path uses event codes. If that assumption differs across SH-X3 revisions, balancing could drop or mis-acknowledge interrupts.

## Test/Build Signals
Build signal is successful compilation with or without `CONFIG_INTC_BALANCING`. Runtime signals are subtle but important: interrupts should continue firing after acknowledgment, and balancing must not cause spurious `NO_IRQ_IGNORE` drops on SMP-capable SH-X3 systems.
