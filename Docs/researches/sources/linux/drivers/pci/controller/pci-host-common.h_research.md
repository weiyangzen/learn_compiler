# Research: sources/linux/drivers/pci/controller/pci-host-common.h

## Purpose
This header declares the shared ECAM host-controller helper APIs implemented by `pci-host-common.c`.

## Important APIs and Data Structures
It forward-declares `struct pci_ecam_ops` and declares `pci_host_common_probe()`, `pci_host_common_init()`, `pci_host_common_remove()`, and `pci_host_common_ecam_create()`. The declarations reference `struct platform_device`, `struct pci_host_bridge`, `struct pci_config_window`, and `struct device` from included users.

## Control Flow
The header has no runtime control flow. It defines the compile-time interface used by generic ECAM host drivers to call the common implementation.

## Dependencies
The header relies on including C files having appropriate PCI and device type declarations available. It intentionally keeps dependencies light by forward-declaring only `struct pci_ecam_ops`.

## Integration Points
`pci-host-generic.c` includes this header to use the common probe/remove helpers. Other host drivers can include it when they need common ECAM creation or bridge initialization.

## Risks
Because several struct types are not forward-declared in this header, include order matters for users that do not already include PCI/platform headers. API signature changes must stay synchronized with the exported implementation in `pci-host-common.c`.

## Test and Build Signals
Build signals include users compiling cleanly against these prototypes and linking against the exported symbols. Runtime behavior is provided by the C implementation, so validation is indirect through ECAM host driver probe and removal.
