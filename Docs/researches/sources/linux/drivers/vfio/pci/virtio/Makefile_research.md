# Research: sources/linux/drivers/vfio/pci/virtio/Makefile

## Purpose

This Makefile builds the virtio VFIO PCI variant module from its source objects and conditionally adds legacy I/O support.

## Important APIs and Data Structures

- `obj-$(CONFIG_VIRTIO_VFIO_PCI) += virtio-vfio-pci.o` declares the module.
- `virtio-vfio-pci-y := main.o migrate.o` always includes driver registration and migration implementation when the module is enabled.
- `virtio-vfio-pci-$(CONFIG_VIRTIO_VFIO_PCI_ADMIN_LEGACY) += legacy_io.o` conditionally includes transitional legacy I/O support.

## Control Flow

Kbuild uses the Kconfig symbols to decide whether to compile the module and which objects compose it. There is no runtime control flow in this file.

## Dependencies

The file depends on the Kbuild composite-object mechanism and the symbols defined in `virtio/Kconfig`. The listed objects depend on VFIO PCI core, virtio PCI, and virtio admin APIs.

## Integration Points

The output module contains the PCI driver in `main.c`, migration ops in `migrate.c`, and optionally the BAR0/config overlay from `legacy_io.c`. The composite object is the loadable unit registered through `module_pci_driver()` in `main.c`.

## Risks

Object selection must stay aligned with conditional declarations in `common.h` and conditional ops in `main.c`. Adding legacy-only references to always-built files without guards would break builds where `CONFIG_VIRTIO_VFIO_PCI_ADMIN_LEGACY` is disabled.

## Test and Build Signals

Build with `CONFIG_VIRTIO_VFIO_PCI=m` and with `CONFIG_VIRTIO_VFIO_PCI_ADMIN_LEGACY` both enabled and disabled. The linked module should include `legacy_io.o` only in the enabled case.
