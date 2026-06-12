# Research: sources/linux/drivers/eisa/pci_eisa.c

## Purpose
This file provides a minimal PCI-to-EISA bridge root provider. It finds PCI devices with EISA bridge class codes, derives the EISA I/O resource from the bridge's parent bus, and registers an EISA root with the core bus scanner.

## Important APIs and Data Structures
The static `pci_eisa_root` is a `struct eisa_root_device` populated from the matching `struct pci_dev`. The main helpers are `pci_enable_device()`, `pci_bus_for_each_resource()`, and `eisa_root_register()`.

## Control Flow
`subsys_initcall_sync(pci_eisa_init_early)` iterates all PCI devices and calls `pci_eisa_init()` for class `PCI_CLASS_BRIDGE_EISA`. The init function enables the PCI device, finds the first I/O resource on the PCI bus, fills the EISA root fields, stores root data on the PCI device, and registers the root.

## Dependencies
The file depends on PCI support, EISA core definitions, and the PCI class code for EISA bridges. Kconfig builds it under `CONFIG_EISA_PCI_EISA`.

## Integration Points
It is an EISA root provider for `eisa-bus.c`. Initcall ordering is chosen so PCI setup has completed but PNP/ISA resource users have not yet claimed resources that EISA probing needs.

## Risks
The implementation assumes one PCI-EISA bridge per machine and uses the first valid I/O resource. Systems with unusual bridge topology or multiple I/O windows may not be represented accurately. It returns `-1` in some failure paths instead of a precise errno.

## Test and Build Signals
Build requires `CONFIG_PCI` and `CONFIG_EISA_PCI_EISA`. Runtime signals include the absence of `No resources available` or `Could not register EISA root` errors and subsequent EISA core slot probing logs.
