# Research: sources/linux/drivers/vfio/pci/virtio/Kconfig

## Purpose

This Kconfig file defines build-time options for the virtio VFIO PCI variant driver and its optional legacy I/O support. The driver targets virtio PCI VF devices and adds migration support on top of generic VFIO PCI when the SR-IOV PF provides the required virtio admin extensions.

## Important APIs and Data Structures

- `CONFIG_VIRTIO_VFIO_PCI` is a tristate option depending on `VIRTIO_PCI` and selecting `VFIO_PCI_CORE`.
- `CONFIG_VIRTIO_VFIO_PCI_ADMIN_LEGACY` is a bool option depending on `VIRTIO_VFIO_PCI` and `VIRTIO_PCI_ADMIN_LEGACY`, defaulting to yes.

## Control Flow

Kconfig selection determines whether `virtio-vfio-pci.o` is built at all and whether `legacy_io.o` is included by the Makefile. Enabling the main option pulls in the VFIO PCI core. Enabling the legacy option compiles the transitional virtio-net BAR0/config overlay paths.

## Dependencies

The main option depends on virtio PCI support and selects the generic VFIO PCI core. Legacy support additionally depends on virtio PCI admin legacy support, because runtime legacy I/O operations use virtio admin commands exposed by the PF.

## Integration Points

- `virtio/Makefile` consumes these symbols to build `main.o`, `migrate.o`, and conditionally `legacy_io.o`.
- `virtio/main.c` conditionally selects VFIO device ops for migration and transitional legacy I/O based on runtime device support and these compile-time options.
- `virtio/common.h` conditionally exposes legacy I/O fields and prototypes.

## Risks

The help text states that migration relies on IOMMU hardware dirty tracking exposed through iommufd; enabling the driver without such runtime support may compile but not provide useful migration. The legacy option defaults on when dependencies are met, so unsupported device/PF combinations must be filtered at runtime.

## Test and Build Signals

Build matrix signals include `VIRTIO_VFIO_PCI=n/m/y` and legacy support enabled or disabled. With the main option enabled, `virtio-vfio-pci.o` should link against VFIO PCI core. With legacy disabled, all conditional legacy symbols must compile out cleanly.
