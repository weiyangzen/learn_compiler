# Research: sources/linux/arch/x86/kernel/apic/io_apic.c

## Purpose
`io_apic.c` is the main x86 IO-APIC implementation. It discovers/registers IO-APIC instances, manages GSI-to-IRQ mapping, programs redirection table entries, implements IO-APIC-backed irqchips and irqdomains, handles timer-routing quirks, and preserves/restores IO-APIC state for remapping and suspend/resume.

## Important APIs/data structures
- Core state:
  - `ioapics[]`: per-IOAPIC metadata including routing range, saved RTEs, domain config, irqdomain, and resource handle.
  - `nr_ioapics`, `gsi_top`, `ioapic_dynirq_base`, `ioapic_initialized`, `ioapic_is_disabled`.
  - `mp_irqs[]`, `mp_irq_entries`, `mp_bus_not_pci`.
- Per-IRQ structures:
  - `struct irq_pin_list`: linked list of `(apic,pin)` mappings.
  - `struct mp_chip_data`: cached RTE template plus trigger/polarity/count/shared-pin state.
- Low-level register APIs: `native_io_apic_read()`, `io_apic_write()`, `ioapic_read_entry()`, `ioapic_write_entry()`, `ioapic_mask_entry()`, `io_apic_eoi()`.
- Mapping/domain APIs:
  - `mp_map_gsi_to_irq()`, `mp_unmap_irq()`, `IO_APIC_get_PCI_irq_vector()`.
  - `mp_register_ioapic()`, `mp_unregister_ioapic()`, `mp_ioapic_registered()`.
  - `mp_irqdomain_alloc/free/activate/deactivate()` and `mp_ioapic_irqdomain_ops`.
- Setup/PM APIs:
  - `enable_IO_APIC()`, `setup_IO_APIC()`, `io_apic_init_mappings()`, `ioapic_insert_resources()`.
  - `save_ioapic_entries()`, `mask_ioapic_entries()`, `restore_ioapic_entries()`.
- IRQ chip implementations: `ioapic_chip`, `ioapic_ir_chip`, `lapic_chip`.

## Control flow
- Early parsing can disable IO-APIC support via `noapic`.
- Enumeration code populates `ioapics[]` and `mp_irqs[]`; `mp_register_ioapic()` validates MMIO space, assigns a unique APIC ID, records the GSI range, and delays irqdomain creation until full setup unless hotplugged later.
- `io_apic_init_mappings()` creates fixmaps/resources for all registered IO-APICs.
- `setup_IO_APIC()` creates per-IOAPIC irqdomains, fixes APIC IDs, synchronizes arbitration IDs, maps MP entries to IRQs, sets default traps, and runs `check_timer()` for legacy timer-route quirks.
- IRQ allocation flows through `mp_map_gsi_to_irq()` and `mp_irqdomain_alloc()`, which derive trigger/polarity attributes, create `mp_chip_data`, and bind the IRQ either to plain vector parenting or interrupt-remapping parenting.
- Activation programs the final MSI-derived routing message into the IO-APIC RTE; affinity updates recompose that message from the parent domain.
- Level-triggered EOI paths either use the IO-APIC EOI register or simulate an EOI by toggling trigger mode, with extra logic for migration and Remote-IRR races.
- Suspend/remapping save current RTEs, mask entries, and restore them later through syscore ops or remapping transitions.

## Dependencies
- Depends on MP/ACPI interrupt-source tables, legacy PIC operations, x86 vector-domain parenting, IRQ remapping, MSI composition, fixmap/MMIO helpers, and clock/timer infrastructure.
- Uses `vector.c` helpers such as `irqd_cfg()`, `irq_complete_move()`, `apic_ack_irq()`, and the vector domain itself as a parent when remapping is absent.

## Integration points
- `apic.c` calls `enable_IO_APIC()`, `setup_IO_APIC()`, `mask_ioapic_entries()`, `restore_ioapic_entries()`, and `disable_ioapic_support()`.
- `msi.c` and remapping code provide parent IRQ domains whose composed MSI messages are translated back into IO-APIC RTE fields.
- Legacy PIC fallback and timer validation paths integrate tightly with boot interrupt-mode transitions.
- Exposes registration APIs for ACPI/DT/hotplug enumeration code.

## Risks
- This file is dense with hardware errata workarounds: Remote-IRR cleanup, ExtINT timer probing, unique-ID repair, broken MP-table routing, and register-order constraints. Small changes can cause lost or stuck interrupts.
- Shared ISA IRQs and mixed trigger/polarity handling depend on `mp_chip_data.count` and attribute reconciliation; mismatches return `-EBUSY` but also indicate firmware inconsistencies.
- Dynamic hotplug registration/unregistration must preserve domain/resource/MMIO invariants or leak mappings or free in-use pins.

## Test/build signals
- Config gates include `CONFIG_X86_IO_APIC`, `CONFIG_ACPI`, `CONFIG_PCI`, `CONFIG_EISA`, `CONFIG_X86_32`, and interrupt-remapping support.
- Runtime diagnostics are rich: timer-route probes, MP-table warnings, APIC-ID repairs, GSI overlap detection, Remote-IRR issues, and resource-allocation failures.
- `device_initcall(ioapic_init_ops)` plus syscore suspend/resume hooks show this file participates in both early platform bring-up and power-management validation.
