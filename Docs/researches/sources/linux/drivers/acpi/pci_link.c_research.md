# Research: sources/linux/drivers/acpi/pci_link.c

## Purpose
Implements ACPI PCI Interrupt Link device support for `PNP0C0F` objects. It discovers possible IRQ routings from firmware, chooses or preserves an active GSI, exposes allocation/free helpers to PCI routing code, and restores link programming after resume.

## Important APIs/Data Structures
`struct acpi_pci_link_irq` stores the active IRQ, trigger/polarity metadata, the possible IRQ list from `_PRS`, and an `initialized` bit. `struct acpi_pci_link` wraps the ACPI device, IRQ state, and a reference count. Key entry points are `acpi_pci_link_allocate_irq()`, `acpi_pci_link_free_irq()`, `acpi_irq_penalty_init()`, `acpi_penalize_isa_irq()`, and `acpi_pci_link_init()`.

## Control Flow
`acpi_pci_link_add()` allocates per-device state, parses `_PRS` via `acpi_pci_link_get_possible()`, samples `_CRS` via `acpi_pci_link_get_current()`, queues the link on `acpi_link_list`, and proactively evaluates `_DIS`. Later `acpi_pci_link_allocate_irq()` locks the global list, calls `acpi_pci_link_allocate()`, scores candidate IRQs with `acpi_irq_get_penalty()`, programs `_SRS` through `acpi_pci_link_set()`, then returns trigger/polarity/name/GSI to callers. Resume goes through `irqrouter_syscore_ops.resume`, which replays `acpi_pci_link_set()` for referenced initialized links.

## Dependencies
Depends on the ACPI namespace/resource walkers (`acpi_walk_resources`, `_PRS`, `_CRS`, `_SRS`, `_DIS`, `_STA`), global ACPI IRQ mode state, Linux PCI core expectations for GSIs, and syscore resume support. Uses `internal.h` ACPI scan registration and `acpi_fetch_acpi_dev()` device lookup.

## Integration Points
Registers as an ACPI scan handler for link devices and exports allocation/free helpers consumed by PCI routing/root code. Boot parameters `acpi_irq_isa=`, `acpi_irq_pci=`, `acpi_irq_balance`, and `acpi_irq_nobalance` alter runtime policy. Penalty helpers also integrate SCI/ISA constraints into PCI IRQ selection.

## Risks
The code only supports one IRQ resource entry per link device index. Firmware inconsistencies between `_PRS`, `_CRS`, and `_SRS` are tolerated by policy, which can mask BIOS bugs. Global mutable penalty state and link refcounts make ordering important during scan, resume, and legacy PIC/IOAPIC configurations.

## Test/Build Signals
Build signal is `acpi_pci_link_init()` registration in ACPI PCI bring-up plus exported symbol use from other ACPI/PCI code. Runtime signals are `Interrupt link ... configured`, `Enabled at IRQ`, `_CRS/_SRS` warnings, and the presence of restored routing after resume.
