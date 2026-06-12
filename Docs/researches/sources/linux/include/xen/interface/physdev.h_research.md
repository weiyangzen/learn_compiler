# Research: sources/linux/include/xen/interface/physdev.h

## Purpose
`physdev.h` defines Xen physical-device hypercall operations for IRQ/PIRQ management, I/O privilege controls, APIC access, PCI device registration, MSI/MSI-X coordination, and debug-port reset notification.

## Important APIs/data structures
- IRQ operations: `physdev_eoi`, `physdev_irq_status_query`, `physdev_pirq_eoi_gmfn`, `physdev_setup_gsi`, and `physdev_get_free_pirq`.
- PIRQ mapping: `physdev_map_pirq`, `physdev_unmap_pirq`, and `MAP_PIRQ_TYPE_*`.
- PCI operations: `physdev_manage_pci`, `physdev_manage_pci_ext`, `physdev_pci_device_add`, `physdev_pci_device`, and `pci_device_reset`.
- Privileged x86 operations: `physdev_set_iopl`, `physdev_set_iobitmap`, and `physdev_apic`.
- Compatibility aliases preserve older uppercase operation names.

## Control flow
Privileged domains call `physdev_op(cmd, args)` with a command-specific structure. Typical PCI interrupt setup asks for or maps a PIRQ, binds event channels elsewhere, services interrupts, and issues EOI when Xen reports it is needed. Device assignment flows announce PCI add/remove/reset and coordinate MSI-X prepare/release windows.

## Dependencies
The header depends on Xen public domain and frame types, x86/APIC concepts, PCI bus/devfn addressing, and event-channel interrupt delivery implemented outside this file.

## Integration points
It is used by Dom0 PCI, IRQ, MSI, ACPI/GSI, and device passthrough code. It complements Xen event-channel and platform operations but focuses on host physical resources exposed to privileged guests.

## Risks
Most operations are privileged and hardware-facing. Incorrect PIRQ, MSI, or PCI reset sequencing can break interrupt routing or passthrough isolation. The compatibility command names can obscure which Xen interface version a caller expects.

## Test/build signals
Build coverage comes from Xen PCI/IRQ code. Runtime signals include successful PCI device assignment, working interrupt delivery/EOI behavior, correct MSI restore after resume, and expected errors for unsupported obsolete operations.
