# Research: sources/linux/drivers/pci/msi/Makefile

## Purpose
This Makefile selects the object files that implement PCI MSI/MSI-X support.

## Important APIs and Data Structures
There are no C APIs or data structures in this file. It defines build-object membership: `pcidev_msi.o` for `CONFIG_PCI`, `api.o`, `msi.o`, and `irqdomain.o` for `CONFIG_PCI_MSI`, and `legacy.o` for `CONFIG_PCI_MSI_ARCH_FALLBACKS`.

## Control Flow
Build control is declarative. Kbuild includes the listed objects when their configuration symbols are enabled.

## Dependencies
The file depends on Kbuild conventions and PCI/MSI configuration symbols. It assumes the corresponding source files exist in the same directory.

## Integration Points
It integrates the MSI subsystem with the broader PCI build. `api.o` provides exported driver-facing APIs, while `msi.o`, `irqdomain.o`, and optional `legacy.o` provide implementation backends.

## Risks
Incorrect object selection can break symbol availability, especially if API code is built without the backend or if architecture fallback support is omitted when required. Since `pcidev_msi.o` is tied to `CONFIG_PCI`, per-device MSI data support may be present even when full MSI allocation APIs are not.

## Test and Build Signals
Build matrix signals are most important: PCI without MSI should build only `pcidev_msi.o`; PCI with MSI should include API and irqdomain support; architecture fallback configurations should include `legacy.o`.
