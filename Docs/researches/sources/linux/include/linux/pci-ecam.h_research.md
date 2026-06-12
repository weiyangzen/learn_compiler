# Research: sources/linux/include/linux/pci-ecam.h

## Purpose
Defines PCI Express Enhanced Configuration Access Mechanism address calculation, ECAM operation descriptors, and config-window management APIs.

## Important APIs/Data Structures
Macros encode bus, device/function, and register offsets into ECAM byte offsets: `PCIE_ECAM_BUS()`, `PCIE_ECAM_DEVFN()`, `PCIE_ECAM_REG()`, and `PCIE_ECAM_OFFSET()`. `struct pci_ecam_ops` wraps PCI ops plus bus shift and optional init/enable/disable callbacks. `struct pci_config_window` stores config resources, bus resources, mappings, parent device, private data, and ops.

## Control Flow
Host controller code creates a config window with `pci_ecam_create()`, uses `pci_ecam_map_bus()` as the PCI config accessor mapper, and frees it with `pci_ecam_free()`. Quirked ECAM ops are conditionally declared for ACPI and PCI quirks.

## Dependencies
Includes PCI, kernel, and platform-device headers. Uses resources, I/O memory pointers, PCI host bridge/device/bus structures, and config ops.

## Integration Points
PCI host bridge drivers and ACPI MCFG lookup use this header to implement standard or quirked PCIe config-space access.

## Risks
Incorrect bus shift, resource bounds, or register masking can address the wrong config space. Some platforms require quirk ops with restricted access widths, so generic ECAM is not always safe.

## Test/Build Signals
Build coverage should include ACPI quirk declarations and generic ECAM host drivers. Runtime signals include successful config reads/writes across buses/devices and correct behavior on quirked controllers.
