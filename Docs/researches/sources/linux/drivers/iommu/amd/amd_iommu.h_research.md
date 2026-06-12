# Research: sources/linux/drivers/iommu/amd/amd_iommu.h

## Purpose
This header is the internal AMD IOMMU interface shared across implementation files. It declares global driver state, initialization and interrupt-remapping entry points, protection-domain operations, PASID/SVA/IOPF helpers, PPR/log handling, cache/TLB flushing APIs, DTE helpers, and feature predicates.

## Important APIs/Data Structures
The header includes `amd_iommu_types.h`, so most structures are defined there. Important declarations include `amd_iommu_prepare`, `amd_iommu_enable`, `amd_iommu_disable`, `amd_iommu_reenable`, `amd_iommu_enable_faulting`, domain allocation/free helpers, SVA/PASID functions, IOPF functions, PPR log functions, cache flush functions, and DTE update functions. Inline helpers include `check_feature`, `check_feature2`, `amd_iommu_v2_pgtbl_supported`, `amd_iommu_gt_ppr_supported`, `iommu_virt_to_phys`, `iommu_phys_to_virt`, `get_pci_sbdf_id`, `get_amd_iommu_from_dev`, `to_pdomain`, and `amd_iommu_make_clear_dte`.

## Control Flow
The header does not execute control flow directly, but it defines call boundaries among AMD source files. Initialization code calls feature and domain helpers declared here; interrupt code calls log restart helpers; domain/device code uses DTE construction/update helpers; optional features are hidden behind compile-time stubs such as `amd_iommu_debugfs_setup()` and `amd_iommu_create_irq_domain()`.

## Dependencies
The header depends on Linux IOMMU core types, AMD-specific type definitions, PCI identifiers, SME address helpers through inlines used by implementation, and optional compile-time symbols such as `CONFIG_AMD_IOMMU_DEBUGFS`, `CONFIG_IRQ_REMAP`, and `CONFIG_DMI`.

## Integration Points
This file is the local ABI between `init.c`, `iommu.c`, `ppr.c`, `pasid.c`, `debugfs.c`, quirks, IRQ remapping, and optional nested/IOMMUFD code. Externs such as `amd_iommu_guest_ir`, `amd_iommu_pgtable`, `amd_iommu_pgsize_bitmap`, and `amd_iommu_hatdis` provide shared policy state.

## Risks
Because this header centralizes internal interfaces, changes can break multiple AMD IOMMU compilation units. Inline feature predicates depend on globally intersected EFR/EFR2 values, so using them before feature discovery can be incorrect. `amd_iommu_make_clear_dte()` preserves IVHD-derived persistent DTE flags; bypassing it could lose firmware-required pass-through or system-management bits.

## Test/Build Signals
Build signals include successful compilation across configs with and without IRQ remapping, DMI, debugfs, and IOMMUFD. Runtime signals include correct feature detection, domain setup, DTE updates, and log restart behavior across the AMD IOMMU implementation files that consume this header.
