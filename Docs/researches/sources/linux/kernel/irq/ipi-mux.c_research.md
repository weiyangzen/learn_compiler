# Research: sources/linux/kernel/irq/ipi-mux.c

## Purpose
Multiplexes multiple virtual IPIs over a single parent hardware IPI by maintaining per-CPU pending and enabled bitmasks.

## Important APIs/data structures
`struct ipi_mux_cpu` holds atomic `enable` and `bits` masks per CPU. Global state includes per-CPU storage `ipi_mux_pcpu`, `ipi_mux_domain`, and parent send callback `ipi_mux_send`. Public APIs are `ipi_mux_process()` and `ipi_mux_create()`. The virtual chip is `ipi_mux_chip`.

## Control flow
`ipi_mux_create()` allocates per-CPU state, creates a named fwnode and linear IPI domain, marks it as single-hwirq IPI, allocates virtual IRQs, and stores the parent send callback. Sending a virtual IPI sets the target CPU's pending bit with release ordering and triggers the parent IPI only if the bit was not already pending and the virtual IPI is enabled. Unmasking enables the bit and sends a parent IPI if work was pending. `ipi_mux_process()` runs on parent IPI receipt, clears enabled pending bits, and dispatches each virtual hwirq through `generic_handle_domain_irq()`.

## Dependencies
Depends on SMP, irqdomain, per-CPU allocation, atomic bit operations, memory barriers, generic IPI/domain handling, and percpu devid flow handling.

## Integration points
Provides virtual IPI virqs to architectures or irqchip drivers that only have one physical IPI mechanism but need multiple logical IPI channels.

## Risks
Correctness depends on the paired memory-ordering comments in send, unmask, and process paths; weakening barriers can lose IPIs. `nr_ipi` is limited to bits in `int`. Only one global mux domain is allowed.

## Test/build signals
Built under `CONFIG_GENERIC_IRQ_IPI_MUX`. Runtime signals include successful domain creation, first virq return from `ipi_mux_create()`, no duplicate create (`-EEXIST`), and delivery of pending virtual IPIs when the parent handler calls `ipi_mux_process()`.
