# Research: sources/linux/drivers/pci/msi/pcidev_msi.c

## Purpose

This file contains unconditional PCI device discovery-time initialization for MSI and MSI-X capability state. It records capability offsets and disables MSI/MSI-X hardware if firmware left it enabled.

## Important APIs/Data Structures

- `pci_msi_init()` locates the MSI capability, disables MSI if enabled, and records a 32-bit MSI address mask for devices without 64-bit MSI address support.
- `pci_msix_init()` locates the MSI-X capability and disables MSI-X if enabled.
- `struct pci_dev` fields touched include `msi_cap`, `msix_cap`, and `msi_addr_mask`.

## Control Flow

Each initializer searches the device capability list. If the capability is absent, it returns immediately. If present, it reads the capability control flags and clears the enable bit if set. The MSI path also checks whether the device supports 64-bit MSI messages and constrains `dev->msi_addr_mask` to 32 bits when it does not.

## Dependencies

The file depends on PCI config-space accessors, capability IDs, and PCI MSI/MSI-X register definitions from the core PCI headers included through `../pci.h`.

## Integration Points

PCI enumeration code calls these helpers while constructing `struct pci_dev` state. Later MSI enable logic in `msi.c` relies on the cached capability offsets and address mask.

## Risks

Firmware may leave MSI or MSI-X enabled before the OS has allocated vectors; failing to disable them can cause unmanaged interrupts during boot. The 32-bit address mask matters because later MSI message verification rejects architecture-assigned addresses above the device's supported mask.

## Test/Build Signals

- Build signal: compiled with the PCI MSI support objects.
- Probe signal: `dev->msi_cap` and `dev->msix_cap` are populated for capable devices.
- Hardware signal: devices discovered with MSI/MSI-X enabled are returned to a disabled state before driver enablement.
