# Research: sources/linux/drivers/iommu/amd/Kconfig

## Purpose
This Kconfig fragment defines AMD IOMMU support and optional AMD-specific extensions. It enables AMD-Vi DMA remapping, interrupt remapping prerequisites, SVA/IOPF support, generic page-table backends, optional IOMMUFD functionality, and optional debugfs inspection.

## Important APIs/Data Structures
`CONFIG_AMD_IOMMU` is the main boolean driver symbol. It selects `SWIOTLB`, PCI ATS/PRI/PASID support, MSI infrastructure, `MMU_NOTIFIER`, `IOMMU_API`, `IOMMU_IOVA`, `IOMMU_SVA`, `IOMMU_IOPF`, `GENERIC_PT`, `IOMMU_PT`, `IOMMU_PT_AMDV1`, and `IOMMU_PT_X86_64`. `CONFIG_AMD_IOMMU_IOMMUFD` gates experimental IOMMUFD acceleration features, and `CONFIG_AMD_IOMMU_DEBUGFS` gates debugfs exposure.

## Control Flow
The main option is visible only on `X86_64 && PCI && ACPI && HAVE_CMPXCHG_DOUBLE`. If selected, it pulls in the common features required by the AMD driver. Optional IOMMUFD support requires both `IOMMUFD` and `AMD_IOMMU`; debugfs support requires both `AMD_IOMMU` and generic `IOMMU_DEBUGFS`.

## Dependencies
Dependencies reflect AMD IOMMU's platform requirements: x86-64, PCI discovery, ACPI IVRS tables, and double-width compare-exchange support. The selected PCI features support device-side translation, page requests, and PASID contexts. The generic page-table dependencies back AMD v1 and x86-64/v2 page-table modes.

## Integration Points
The AMD Makefile consumes these symbols to include base driver objects and optional `iommufd.o`, `nested.o`, and `debugfs.o`. The top-level IOMMU Kconfig sources this file, and the top-level Makefile descends into `drivers/iommu/amd/` when `CONFIG_AMD_IOMMU` is enabled.

## Risks
The debugfs help text explicitly warns against production use because it exposes internals. `AMD_IOMMU_IOMMUFD` is marked experimental. Since `AMD_IOMMU` selects many generic features, dependency mistakes can have wide build impact. The option is boolean, so AMD IOMMU support is built-in rather than modular here.

## Test/Build Signals
A valid AMD configuration should select the expected generic IOMMU, IOVA, SVA, IOPF, PCI ATS/PRI/PASID, and page-table symbols. Build output should include base AMD objects whenever `CONFIG_AMD_IOMMU=y`; optional objects should appear only when their feature symbols are enabled.
