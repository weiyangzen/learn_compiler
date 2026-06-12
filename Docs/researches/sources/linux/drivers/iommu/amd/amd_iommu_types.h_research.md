# Research: sources/linux/drivers/iommu/amd/amd_iommu_types.h

## Purpose
This header defines the AMD IOMMU driver's hardware constants, feature bits, command/event/PPR/GA log formats, DTE and IRTE bit layouts, global state declarations, and core in-memory structures for PCI segments, IOMMU hardware instances, protection domains, device data, interrupt remapping, nested domains, and vIOMMU state.

## Important APIs/Data Structures
Major structures include `struct amd_iommu_pci_seg`, `struct amd_iommu`, `struct protection_domain`, `struct iommu_dev_data`, `struct dev_table_entry`, `struct iommu_cmd`, `struct unity_map_entry`, `struct irq_remap_table`, `struct amd_ir_data`, `struct amd_irte_ops`, `struct amd_iommu_viommu`, and `struct nested_domain`. Important constants cover MMIO offsets, EFR/EFR2 feature masks, control bits, event types, command types, device table entry fields, command/event/PPR/GA log sizes, page-size masks, interrupt-remapping table lengths, and page-table modes.

## Control Flow
This file is declarative, but it shapes control flow in the implementation. Iteration macros such as `for_each_iommu`, `for_each_pci_segment`, and `for_each_pdom_dev_data` define common traversal patterns. Feature macros such as `FEATURE_SNPAVICSUP_GAM`, `FEATURE_NUM_INT_REMAP_SUP_2K`, and DTE/PPR extraction helpers guide initialization, interrupt remapping, page request handling, and domain attachment decisions.

## Dependencies
The header depends on Linux bitfield, IOMMU, MMU notifier, mutex/list/spinlock, PCI, MSI, iommufd, IRQ, generic page-table, and UAPI iommufd headers. It declares externs for global lists, feature state, IOMMU ops, and interrupt-remapping operation tables that are defined elsewhere in the AMD driver.

## Integration Points
Every AMD IOMMU implementation file uses this header either directly or through `amd_iommu.h`. It also bridges to generic page-table infrastructure through the `protection_domain` union and `PT_IOMMU_CHECK_DOMAIN` checks. Optional IRQ remapping uses `union irte`, `struct irte_ga`, and `struct amd_irte_ops` to abstract 32-bit versus 128-bit IRTE formats.

## Risks
The bit definitions mirror hardware formats; an incorrect mask, shift, size, or alignment constant can corrupt hardware programming. Many structures are shared across initialization, interrupt handling, DMA domain management, and nested virtualization, so layout changes require broad validation. PASID support is explicitly limited to 16 bits by `PASID_MASK` despite wider architectural wording.

## Test/Build Signals
Build signals include successful compilation of all AMD objects and generic page-table domain layout checks. Runtime signals include correct MMIO programming, command buffer operation, event/PPR/GA log parsing, DTE construction, IRQ remapping behavior, domain attachment, PASID/GCR3 handling, and optional nested/IOMMUFD paths.
