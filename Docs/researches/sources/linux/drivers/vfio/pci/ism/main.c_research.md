# Research: sources/linux/drivers/vfio/pci/ism/main.c

## Purpose
This file implements the IBM ISM vfio-pci variant driver for s390. It overrides PCI config and BAR access to avoid unsupported PCI MIO instructions and to use the required zPCI load/store-block instructions.

## Important APIs and Data Structures
It defines ISM-specific offset encoding with a 48-bit shift, `struct ism_vfio_pci_core_device`, `ism_pci_ops`, and a PCI driver matching IBM ISM devices through `PCI_DRIVER_OVERRIDE_DEVICE_VFIO`.

## Control Flow
Probe allocates a vfio-pci-core wrapper with ISM ops and registers it. Open enables vfio-pci-core. Reads dispatch to config or BAR handlers; BAR reads use `__zpci_load()` in width-aligned chunks, while BAR writes allocate a page-aligned store block and use `__zpci_store_block()`. Region info reports ISM-specific offsets and sizes. Remove unregisters the core device and drops the VFIO reference.

## Dependencies
Dependencies include vfio-pci-core internals, s390 zPCI helpers, kmem caches for store blocks, PCI resource APIs, and IOMMUFD physical callbacks.

## Integration Points
It integrates with vfio-pci-core for common ioctl, request, matching, token UUID, close, and IOMMUFD behavior while replacing read/write and region info handling.

## Risks
Writes are limited by `zdev->maxstbl` and cannot cross a page boundary. Offset encoding uses 48 bits to support the large ISM BAR0 address space. Access paths must avoid MIO on ISM hardware.

## Test and Build Signals
Signals include successful s390 build, probe on IBM ISM IDs, config read/write through common path, BAR read via zPCI load, BAR write via store-block, region info offsets using the ISM shift, and vfio-pci-core registration lifecycle.
