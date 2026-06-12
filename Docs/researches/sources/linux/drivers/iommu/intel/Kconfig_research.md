# Research: sources/linux/drivers/iommu/intel/Kconfig

## Purpose
This Kconfig file declares Intel VT-d/DMAR support, debug/performance options, SVM support, default enablement policy, scalable-mode default policy, floppy workaround, and Intel IOMMU performance events.

## Important APIs/Data Structures
Main symbols include `INTEL_IOMMU`, `DMAR_TABLE`, `DMAR_PERF`, `DMAR_DEBUG`, `INTEL_IOMMU_DEBUGFS`, `INTEL_IOMMU_SVM`, `INTEL_IOMMU_DEFAULT_ON`, `INTEL_IOMMU_FLOPPY_WA`, `INTEL_IOMMU_SCALABLE_MODE_DEFAULT_ON`, and `INTEL_IOMMU_PERF_EVENTS`.

## Control Flow
Configuration flow centers on `INTEL_IOMMU`, which depends on PCI MSI, ACPI, and x86, and selects core IOMMU, generic page-table, IOMMUFD driver support when available, ATS/PRI/PASID, SWIOTLB, and Intel generic page-table formats. Sub-options are gated inside `if INTEL_IOMMU`.

## Dependencies
It depends on platform capabilities and subsystem configs such as `PCI_MSI`, `ACPI`, `X86`, `X86_64`, `IOMMU_DEBUGFS`, `IOMMUFD`, `PERF_EVENTS`, and floppy block-device support.

## Integration Points
The selected generic page-table symbols connect Intel IOMMU code to `generic_pt` x86_64 and VT-d second-stage backends. Build options feed `intel/Makefile` to include debugfs, SVM, perf, DMAR table, and IRQ remapping objects.

## Risks
`INTEL_IOMMU_DEBUGFS` warns against production use. Default-on and scalable-mode default-on alter boot behavior. Selecting generic page-table formats means Intel builds depend on the template framework and its feature constraints.

## Test/Build Signals
Configuring `INTEL_IOMMU=y` should select the required generic and Intel dependencies. Build output should include Intel core objects and optional modules according to the sub-options selected.
