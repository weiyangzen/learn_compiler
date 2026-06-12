# Research: sources/linux/arch/x86/pci/irq.c

## Purpose
`irq.c` is the x86 legacy PCI INTx routing engine. It discovers `$PIR`/`$IRT` tables, identifies the chipset-specific PIRQ router, chooses or programs IRQ lines, applies DMI routing quirks, and backs the default `pcibios_enable_irq`/`pcibios_disable_irq` callbacks.

## Important APIs/data structures
- `struct irq_routing_table` and `struct irq_info`: firmware-provided routing topology.
- `struct irq_router`: chipset router operations with `get`, `set`, and optional level-trigger callback.
- `pcibios_irq_mask` and `pirq_penalty[]`: policy inputs for IRQ selection.
- `pcibios_lookup_irq()`: core routing decision routine.
- Router probe tables for Intel, VIA, ALI, AMD, SiS, ServerWorks, ITE, OPTI, and others.

## Control flow
Boot-time init scans BIOS memory for routing tables, optionally falls back to BIOS IRQ scanning, then finds an interrupt router and penalizes exclusive or ISA-heavy IRQs. Device fixup later iterates all PCI devices, normalizes bogus IRQs, and resolves missing assignments by tracing swizzled bridge pins back to a root routing entry, reading or programming the router, and updating all devices sharing the same PIRQ link.

## Dependencies
It depends on PCI config access, IO-APIC helpers, ACPI GSI penalties, DMI matching, old chipset port-IO helpers, and optional BIOS routing services from `pcbios.c`.

## Integration points
This is the default backend for `pcibios_enable_irq` and `pcibios_disable_irq` unless a platform like Xen or Intel MID overrides them. It also feeds `x86_init.pci.fixup_irqs()`.

## Risks
The file contains large amounts of legacy chipset knowledge and firmware workarounds. A bad routing table or wrong router match can silently assign unusable IRQs. MP-table and IO-APIC fallback paths are similarly heuristic.

## Test/build signals
Runtime signals include routing-table discovery logs, router identification, `PCI INT X -> IRQ Y` messages, and DMI quirk notices. The default callback assignments near the top are a structural build signal.
