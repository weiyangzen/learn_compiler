# Research: sources/linux/kernel/irq/ipi.c

## Purpose
Provides generic APIs for reserving, destroying, querying, and sending inter-processor interrupts through IPI irq domains.

## Important APIs/data structures
Public APIs include `irq_reserve_ipi()`, `irq_destroy_ipi()`, `ipi_get_hwirq()`, `__ipi_send_single()`, `__ipi_send_mask()`, `ipi_send_single()`, and `ipi_send_mask()`. It operates on `struct irq_domain`, `struct irq_data`, `struct irq_chip`, affinity masks, and `ipi_offset`.

## Control flow
`irq_reserve_ipi()` validates that the domain is an IPI domain and the destination is a non-empty subset of possible CPUs. Single-hwirq domains allocate one virq; per-CPU domains require a consecutive CPU mask and allocate one virq per CPU. It allocates descriptors, allocates domain IRQs, stores affinity and offset, and marks virqs no-balancing. Send APIs verify chip callbacks and destination membership, then call either `ipi_send_single` or `ipi_send_mask`, translating to per-CPU irq_data when necessary. Destroy frees either the selected per-CPU range or the single virq.

## Dependencies
Depends on SMP IPI domain support, irqdomain descriptor allocation, irqchip IPI callbacks, cpumask helpers, and IRQ no-balancing status flags.

## Integration points
Used by architecture and irqchip code to expose IPIs as Linux IRQs. `ipi-mux.c` creates an IPI domain whose chip implements `ipi_send_mask()`.

## Risks
Per-CPU IPI reservations reject destination masks with holes, so callers needing sparse destinations must reserve multiple ranges. Public send functions validate and warn on bad inputs, while internal fast paths skip checks unless `DEBUG` is enabled. Incorrect `ipi_offset` breaks hwirq lookup and per-CPU send translation.

## Test/build signals
Built under `CONFIG_GENERIC_IRQ_IPI`. Signals include successful reservation for valid masks, `INVALID_HWIRQ` for out-of-mask lookup, rejected non-IPI domains, and successful single/mask sends through chip callbacks.
