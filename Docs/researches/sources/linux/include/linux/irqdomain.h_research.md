# Research: sources/linux/include/linux/irqdomain.h

## Purpose
This header defines IRQ domains, the translation layer between firmware/hardware interrupt numbers and Linux virtual IRQ numbers. It supports linear, tree, legacy, no-map, hierarchical, IPI, MSI, and generic-chip domains.

## Important APIs and Data Structures
Core structures are `struct irq_fwspec`, `struct irq_fwspec_info`, `struct irq_domain_ops`, `struct irq_domain`, and `struct irq_domain_info`. Key APIs include fwnode allocation/free helpers, `irq_domain_instantiate()`, `irq_domain_create_simple()`, `irq_domain_create_legacy()`, `irq_domain_create_linear()`, `irq_domain_create_tree()`, mapping creation/disposal, reverse lookup, xlate/translate helpers, IPI reservation, hierarchy allocation/free/activation, and MSI wired allocation helpers.

## Control Flow
An interrupt controller creates an IRQ domain with ops and firmware identity. Device interrupt specs are translated into hwirq/type pairs, mapped to Linux IRQ descriptors, configured with chip/handler data, then activated when requested. Hierarchical domains allocate parent resources and propagate activation/deactivation upward.

## Dependencies
The header depends on IRQ domain bus tokens, irq handler types, OF/fwnode support, mutexes, radix trees, IRQ descriptors, cpumasks, MSI support, and `CONFIG_IRQ_DOMAIN`/`CONFIG_IRQ_DOMAIN_HIERARCHY`.

## Integration Points
It is the central link between firmware descriptions, irqchip drivers, MSI domains, IPI allocation, generic IRQ descriptors, and device drivers consuming interrupts.

## Risks
Domain flags and bus tokens must be chosen correctly when multiple domains share one firmware node. Reverse-map size and hwirq limits must match hardware or mappings can alias, fail, or leak.

## Test/Build Signals
Builds should cover flat and hierarchical IRQ domains, OF and fwnode users, MSI enabled/disabled, and generic chip allocation. Runtime tests should cover mapping, unmapping, reverse lookup, firmware translation, parent allocation, activation/deactivation, and domain removal.
