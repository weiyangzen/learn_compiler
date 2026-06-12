# Research: sources/linux/drivers/acpi/ioapic.c

## Purpose
This file manages I/O APIC devices that appear through ACPI after boot, primarily on hotplugged PCI root complexes. It discovers ACPI IOAPIC/IOxAPIC namespace objects, claims their resources, and registers or unregisters them with the interrupt core.

## Important APIs/Data Structures
- `struct acpi_pci_ioapic` stores the root-handle owner, target ACPI handle, GSI base, memory resource, optional backing PCI device, and list linkage.
- `acpi_ioapic_add()` walks a namespace subtree to discover candidate IOAPIC devices.
- `handle_ioapic_add()` performs the heavy lifting for each matching object.
- `pci_ioapic_remove()` and `acpi_ioapic_remove()` release PCI resources and unregister the logical IOAPIC objects.
- `setup_res()` extracts a usable MMIO resource from `_CRS`.

## Control Flow
- `acpi_ioapic_add(root_handle)` walks ACPI device nodes beneath a root and feeds them to `handle_ioapic_add()`.
- Candidate filtering first checks for `_GSB` and HID values `ACPI0009` or `ACPI000A`.
- For each match, the code avoids duplicates, evaluates `_GSB` for the GSI base, optionally enables a backing PCI device and claims BAR0, falls back to `_CRS` MMIO if needed, inserts the resource into `iomem_resource`, and calls `acpi_register_ioapic()`.
- Successfully managed objects are appended to `ioapic_list`.
- Removal paths release claimed PCI region state, unregister the IOAPIC, free any inserted MMIO resource, and remove list nodes.

## Dependencies
- ACPI namespace walking, object-info queries, and resource parsing.
- PCI device lookup and enable/disable APIs.
- Interrupt-core helpers `acpi_ioapic_registered()`, `acpi_register_ioapic()`, and `acpi_unregister_ioapic()`.
- Global I/O memory resource management.

## Integration Points
- ACPI PCI-root hotplug flows can call `acpi_ioapic_add()` when a new root bridge appears and later pair it with `pci_ioapic_remove()` / `acpi_ioapic_remove()`.
- The file bridges ACPI namespace descriptions to the Linux interrupt-controller registration path.

## Risks
- Resource ownership is complicated because MMIO may come from PCI BAR0 or from `_CRS`; cleanup must mirror the chosen acquisition path.
- Duplicate detection is based on ACPI handle and registration helpers; firmware irregularities can still complicate hotplug races.
- If `acpi_unregister_ioapic()` reports busy on removal, the logical object remains a teardown problem for the caller.

## Test/Build Signals
- Build depends on ACPI plus PCI-related helpers referenced from the file.
- Runtime evidence includes info logs showing the IOAPIC type, resource range, and GSI base.
- Hotplug validation requires add/remove cycles that leave `ioapic_list` and PCI resource state clean.
