# Research: sources/linux/drivers/irqchip/irq-ompic.c

## Purpose
This driver supports the OpenRISC Open Multi-Processor Interrupt Controller used for inter-processor interrupts. It sends IPI messages by writing per-CPU control registers and handles incoming per-CPU IRQs by draining a per-CPU pending operation bitmap.

## Important APIs/Data Structures
`DEFINE_PER_CPU(unsigned long, ops)` stores pending IPI message bits per CPU. `ompic_base` is the mapped register block, and `ipi_dummy_dev` provides per-CPU IRQ device IDs. Register helpers use big-endian I/O access.

## Control Flow
`ompic_of_init()` validates that only one controller exists, checks the resource size covers all possible CPUs, maps registers, parses the shared per-CPU IRQ, marks it percpu, requests it with `request_percpu_irq()`, and registers `ompic_raise_softirq()` through `set_smp_cross_call()`. Raising an IPI sets the target CPU's pending bit and writes a generated control word from the source CPU. The handler acknowledges the local IRQ, atomically exchanges and clears pending bits, and calls `handle_IPI()` for each set message.

## Dependencies
It depends on OpenRISC SMP IPI infrastructure, OF address/IRQ parsing, percpu IRQ APIs, big-endian MMIO accessors, and Linux interrupt request helpers.

## Integration Points
The compatible is `"openrisc,ompic"`. The driver does not expose a conventional IRQ domain; it integrates directly with SMP cross-call delivery.

## Risks
Resource sizing depends on `num_possible_cpus()`. Duplicate controllers are rejected. Memory ordering relies on OpenRISC atomic `set_bit()` and `xchg()` providing barriers, as documented in comments. Failure after IRQ mapping must dispose the mapping and unmap registers.

## Test/Build Signals
Signals include successful percpu IRQ request, cross-call registration, IPI delivery to each target CPU, acknowledgement clearing the hardware pending state, and no duplicate-controller probe.
