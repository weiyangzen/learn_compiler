# Research: sources/linux/arch/x86/pci/xen.c

## Purpose
`xen.c` adapts x86 PCI interrupt and MSI handling for Xen PV guests, HVM guests, and Xen initial-domain cases, including ACPI GSI registration overrides and Xen-specific MSI irqdomain creation.

## Important APIs/data structures
- `xen_pcifront_enable_irq()`: PV frontend INTx path.
- `xen_register_pirq()` / `xen_register_gsi()`: hypervisor-backed GSI/PIRQ registration.
- `xen_msi_ops`: runtime-selected MSI setup/teardown vtable.
- MSI helpers for PV frontend, HVM, and initial domain.
- `xen_create_pci_msi_domain()`: installs an MSI irqdomain tied to Xen semantics.

## Control flow
Different init functions activate for PV guests, HVM guests, or Dom0. They override `pcibios_enable_irq`, optionally redirect ACPI GSI registration, and install Xen MSI behavior. MSI setup then allocates or maps PIRQs through Xen hypercalls or frontend backends, binds them to Linux IRQs, and exposes them through the PCI MSI domain API.

## Dependencies
It depends on Xen hypervisor interfaces, event channels, Xen PCI frontend hooks, ACPI registration callbacks, APIC state, and generic Linux MSI domain infrastructure.

## Integration points
This file plugs into `x86_init`, `pcibios_enable_irq`, ACPI GSI registration, and the PCI MSI domain layer. `init.c` explicitly orders MSI-domain creation after platform hooks so Xen can replace the default domain constructor.

## Risks
Behavior is highly mode-dependent. A mismatch between PV/HVM/initial-domain assumptions and actual hypervisor capabilities can break IRQ delivery. MSI teardown and restore paths also rely on Xen hypercalls remaining consistent across suspend or reboot flows.

## Test/build signals
Runtime logs include `PCI: setting up Xen PCI frontend stub`, GSI/PIRQ mapping messages, and Xen MSI debug output. Exported symbol `xen_pci_frontend` is a linkage signal for frontend backends.
