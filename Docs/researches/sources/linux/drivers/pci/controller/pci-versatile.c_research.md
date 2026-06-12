# Research: sources/linux/drivers/pci/controller/pci-versatile.c

## Purpose
This file implements the ARM Versatile PCI host controller driver. It maps Versatile PCI controller registers and config spaces, identifies and hides the FPGA PCI core's own slot, programs inbound memory mappings, and registers the host bridge.

## Important APIs/data structures
The file uses global MMIO pointers `versatile_pci_base` and `versatile_cfg_base[2]` for controller and config windows. `pci_versatile_ops` uses `versatile_map_bus()` with generic 32-bit config reads and generic writes. The `pci_slot_ignore` bitmap tracks slots that should not be accessed, including user-specified slots from the `pci_slot_ignore=` boot parameter and the detected controller slot.

## Control flow
Probe allocates a host bridge, maps controller and config resources, programs PCI inbound memory maps from host bridge windows, scans local config space to find the Versatile FPGA PCI device by vendor/device and class ID, marks that slot ignored, writes the self-ID register, enables memory/master/cacheline invalidate on the local core, maps inbound BARs to SDRAM, writes a QEMU compatibility signal to `PCI_INTERRUPT_LINE`, sets `PCI_REASSIGN_ALL_BUS`, assigns PCI ops, and calls `pci_host_probe()`.

Config mapping rejects ignored slots and otherwise returns an address in the type-1 config window using bus, devfn, and offset.

## Dependencies
The driver depends on platform resource mapping, OF PCI host bridge window parsing, generic PCI config helpers, the PCI core's host bridge allocation/probing APIs, and a boot-parameter parser through `__setup`.

## Integration points
The platform driver matches `arm,versatile-pci` and is registered with `module_platform_driver()`. It integrates with the PCI core through `bridge->ops = &pci_versatile_ops`, `pci_add_flags(PCI_REASSIGN_ALL_BUS)`, and `pci_host_probe()`.

## Risks
The driver uses global controller/config pointers, which assumes a single controller instance. Slot filtering is coarse and can hide devices if the boot parameter or self-core detection is wrong. The driver relies on fixed controller identity values to locate the PCI core. Resource programming assumes memory windows can be mapped using high address bits and host SDRAM identity assumptions.

## Test/build signals
Build signals include `MODULE_DEVICE_TABLE(of, versatile_pci_of_match)` and `module_platform_driver(versatile_pci_driver)`. Runtime signals include "PCI core found" logs, errors when the core is not found, QEMU IRQ mapping behavior via the `PCI_INTERRUPT_LINE` write, and successful enumeration after all bus numbers are reassigned.
