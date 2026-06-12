# Research: sources/linux/include/linux/irq.h

## Purpose
This header is the generic IRQ subsystem interface for low-level interrupt-controller code. It defines IRQ trigger/status flags, `irq_data`, `irq_chip`, generic chip helpers, descriptor allocation APIs, affinity/migration helpers, flow handlers, MSI hooks, IPI helpers, and top-level IRQ handler registration.

## Important APIs and Data Structures
Core structures are `struct irq_common_data`, `struct irq_data`, `struct irq_chip`, `struct irq_chip_regs`, `struct irq_chip_type`, `struct irq_chip_generic`, `struct irq_domain_chip_generic`, and `struct irq_domain_chip_generic_info`. Key enums define `IRQ_TYPE_*`, `IRQD_*` state bits, `IRQCHIP_*` flags, and `IRQ_GC_*` flags. Important APIs include `irq_set_chip()`, `irq_set_handler_data()`, `irq_set_chip_data()`, `irq_set_irq_type()`, `irq_set_vcpu_affinity()`, `irq_alloc_descs()`, `irq_free_descs()`, generic chip setup functions, IRQ matrix functions, and `set_handle_irq()`.

## Control Flow
IRQ controller drivers map a hardware interrupt into `irq_data`, install an `irq_chip` and flow handler, then the generic core dispatches interrupts through descriptor handlers such as `handle_level_irq()`, `handle_edge_irq()`, or `handle_fasteoi_irq()`. Chip callbacks perform hardware operations for mask, unmask, ack, EOI, affinity, wake, and hierarchy forwarding.

## Dependencies
The header depends on spinlocks, cpumasks, topology, I/O accessors, irq descriptor and handler types, architecture IRQ definitions, and optional IRQ domain hierarchy, SMP, MSI, generic chip, sparse IRQ, and multi-handler configs.

## Integration Points
This is the primary integration contract between interrupt controller drivers, IRQ domains, MSI infrastructure, CPU hotplug, power management, kexec masking, and architecture entry code.

## Risks
The header itself warns generic code should not include it casually. State bits must be changed through accessors, not by direct mutation. Incorrect chip flags, affinity updates, or flow handler selection can produce lost interrupts, spurious interrupts, or CPU-hotplug failures.

## Test/Build Signals
Builds should cover SMP/non-SMP, hierarchy/non-hierarchy, generic chip, sparse IRQ, and multi-handler variants. Runtime signals include correct trigger type changes, affinity migration, suspend/wake behavior, MSI composition, and no spurious/unhandled interrupt regressions.
