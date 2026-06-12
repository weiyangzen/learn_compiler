# Research: sources/linux/drivers/iommu/Makefile

## Purpose
This Makefile maps IOMMU Kconfig symbols to directories and object files. It builds the generic IOMMU core, optional helpers, page-table implementations, debugfs/sysfs support, DMA integration, and vendor/platform drivers.

## Important APIs/Data Structures
The key kbuild variables are `obj-y` and `obj-$(CONFIG_...)`. Always-included directories are `arm/` and `iommufd/`. Conditional directories include `amd/`, `intel/`, `riscv/`, and generic page-table format support. Core objects are gated by symbols such as `IOMMU_API`, `IOMMU_SUPPORT`, `IOMMU_DMA`, `IOMMU_IO_PGTABLE`, `IOMMU_IOVA`, `OF_IOMMU`, `IRQ_REMAP`, `IOMMU_SVA`, and `IOMMU_IOPF`.

## Control Flow
During kbuild, enabled configuration symbols expand to the corresponding object list. For example, `CONFIG_IOMMU_API` builds `iommu.o`, trace support, and sysfs support; `CONFIG_IOMMU_DMA` builds `dma-iommu.o`; hardware driver symbols build their respective driver objects.

## Dependencies
This file depends on symbols defined in `drivers/iommu/Kconfig` and sourced vendor Kconfig files. It also depends on matching source files and directories existing for each object entry.

## Integration Points
It is the build integration point between the IOMMU subsystem configuration and compiled code. Vendor directories such as `amd/` provide their own Makefiles, while generic helpers are compiled directly from this directory.

## Risks
Incorrect object gating can create unresolved symbols, missing runtime functionality, or unnecessary code inclusion. Since `arm/` and `iommufd/` are always listed as directories, their internal Makefiles must handle their own config gating correctly. Adding a new Kconfig symbol without a Makefile entry will silently omit its implementation from builds.

## Test/Build Signals
Build validation should check representative configurations: no IOMMU support, generic API only, DMA API support, debugfs support, page-table formats, IRQ remapping, and at least one vendor driver such as AMD. Expected object inclusion can be verified through kbuild logs or generated module/object artifacts.
