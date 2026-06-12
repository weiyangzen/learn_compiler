# Research: sources/linux/drivers/vfio/pci/Kconfig

## Purpose
This Kconfig file defines VFIO support for PCI devices and includes PCI variant-driver configurations.

## Important APIs and Data Structures
Symbols include `VFIO_PCI_CORE`, `VFIO_PCI_INTX`, `VFIO_PCI`, `VFIO_PCI_VGA`, `VFIO_PCI_IGD`, `VFIO_PCI_ZDEV_KVM`, and `VFIO_PCI_DMABUF`. It sources mlx5, ISM, HiSilicon, PDS, virtio, NVGrace GPU, QAT, and Xe PCI variant Kconfigs.

## Control Flow
The menu is visible under `PCI`. Enabling generic `VFIO_PCI` selects the core. Optional extensions add VGA, IGD, s390 zdev, and dma-buf support based on architecture and subsystem dependencies.

## Dependencies
Dependencies include `PCI`, architecture gates such as `X86` and `S390`, `KVM`, `PCI_P2PDMA`, `DMA_SHARED_BUFFER`, and variant-driver dependencies sourced from subdirectories.

## Integration Points
These symbols drive `drivers/vfio/pci/Makefile` and determine whether generic vfio-pci, vfio-pci-core, and specific variant drivers are built.

## Risks
Variant drivers rely on `VFIO_PCI_CORE`; missing selects would produce link failures. Optional features change userspace-visible region and migration behavior, so ABI expectations depend on config.

## Test and Build Signals
Signals include clean builds for generic vfio-pci, architecture-specific options, dma-buf gating, and each sourced variant driver configuration.
