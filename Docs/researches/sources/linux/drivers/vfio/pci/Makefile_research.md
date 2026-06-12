# Research: sources/linux/drivers/vfio/pci/Makefile

## Purpose
This Makefile builds vfio-pci core, generic vfio-pci, and PCI variant driver subdirectories.

## Important APIs and Data Structures
`vfio-pci-core.o` is composed from core, interrupt, read/write, and config objects plus optional zdev and dma-buf objects. `vfio-pci.o` includes generic PCI binding and optional IGD support. Variant subdirectories are gated by symbols such as `MLX5_VFIO_PCI`, `ISM_VFIO_PCI`, and `HISI_ACC_VFIO_PCI`.

## Control Flow
Kbuild emits core and generic objects according to their configs, then descends into enabled variant directories. Each variant provides its own PCI driver using vfio-pci-core helpers.

## Dependencies
Dependencies come from the PCI Kconfig symbols and optional platform features such as zdev KVM or dma-buf support.

## Integration Points
This Makefile connects the PCI VFIO core with the HiSilicon, ISM, mlx5, and other variant drivers researched in this group.

## Risks
Variant directory gates must match their Kconfig symbol names. Core object membership affects all variant drivers, so changing core file lists has wide build impact.

## Test and Build Signals
Expected signals are successful `vfio-pci-core.o` and `vfio-pci.o` builds, optional object inclusion under feature configs, and subdirectory traversal only for enabled variant drivers.
