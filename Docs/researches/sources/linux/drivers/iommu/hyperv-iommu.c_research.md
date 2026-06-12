# Research: sources/linux/drivers/iommu/hyperv-iommu.c

## Purpose
This file implements Hyper-V IRQ remapping domain support for x86, including a guest stub path for Hyper-V without IO-APIC remapping and a root-partition path that maps IO-APIC interrupts through Hyper-V hypercalls.

## Important APIs/Data Structures
Key objects are `hyperv_irq_remap_ops`, `hyperv_ir_domain_ops`, `hyperv_root_ir_domain_ops`, `hyperv_ir_chip`, `hyperv_root_ir_chip`, `ioapic_ir_domain`, `ioapic_max_cpumask`, and `struct hyperv_root_ir_data`. Root data stores IO-APIC ID, trigger mode, and the current `hv_interrupt_entry`.

## Control Flow
`hyperv_prepare_irq_remapping()` checks Hyper-V environment and MSI extended destination ID state, creates an IRQ domain, and either selects guest or root operations. Guest allocation delegates to the parent domain, replaces the irq chip, and constrains affinity to CPUs with APIC IDs under 256. Root allocation allocates per-IRQ chip data, and composing an MSI message unmaps any previous IO-APIC interrupt, maps the new CPU/vector through Hyper-V, and converts the resulting route entry into MSI arch fields.

## Dependencies
It depends on `CONFIG_IRQ_REMAP`, x86 APIC/IRQ-domain infrastructure, Hyper-V helpers and hypercalls, IO-APIC route structures, and the local `irq_remapping.h`.

## Integration Points
The exported `hyperv_irq_remap_ops` plugs into the x86 IRQ remapping selection path. Root partition logic integrates with Hyper-V interrupt mapping APIs, while guest logic integrates with the normal x86 parent IRQ domain.

## Risks
Guest IO-APIC affinity is limited by 8-bit APIC IDs. Root MSI composition silently returns if `hv_map_ioapic_interrupt()` fails, leaving message contents zeroed. IRQ allocation supports only single IO-APIC IRQs.

## Test/Build Signals
Build requires `CONFIG_IRQ_REMAP` for this code to compile. Runtime signals include IRQ domain creation named `HYPERV-IR` or `HYPERV-ROOT-IR`, successful IO-APIC IRQ allocation, and correct affinity/vector cleanup behavior.
