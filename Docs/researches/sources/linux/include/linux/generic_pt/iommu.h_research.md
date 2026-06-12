# Research: sources/linux/include/linux/generic_pt/iommu.h

## Purpose
This header maps the generic radix page-table framework onto the IOMMU domain API. It defines common IOMMU page-table operations, driver hardware hooks, configuration structures, and generated format-specific prototypes.

## Important APIs/Data Structures
`struct pt_iommu` embeds `struct iommu_domain` and stores ops, driver ops, NUMA node, and IOMMU device for DMA cache flushing. `struct pt_iommu_ops` provides `map_range`, `unmap_range`, `set_dirty`, `get_info`, and `deinit`. `struct pt_iommu_driver_ops` supplies dynamic-top hardware update hooks. `struct pt_iommu_cfg` holds common feature and address-width limits. Macros generate format-specific structs and prototypes for `amdv1`, `amdv1_mock`, `vtdss`, `riscv_64`, and `x86_64`.

## Control Flow
Drivers initialize a format-specific `pt_iommu_*` table, expose IOMMU domain ops, and call generic map/unmap through the ops table while holding their own VA range locks. Dynamic top updates acquire a driver-provided spinlock, update hardware references, and then publish the new top.

## Dependencies
The header depends on `generic_pt/common.h`, IOMMU core types, mm types, dirty bitmap types, and GFP allocation flags.

## Integration Points
IOMMU drivers can overlay their existing domain with `struct pt_iommu` and use `IOMMU_PT_DOMAIN_OPS()`/`IOMMU_PT_DIRTY_OPS()` for domain callbacks. IOMMUFD testing uses dirty helpers and the AMD mock format.

## Risks
The caller must enforce range locking; the generic ops do not provide it. `unmap_range()` cannot subdivide mappings created by `map_range()`. Dynamic-top features require correct hardware synchronization or translations can disappear or stale-walk.

## Test/Build Signals
Build with `CONFIG_IOMMU_PT`, affected IOMMU drivers, and selftests. Runtime signals include map/unmap accounting, iova-to-phys, dirty tracking, IOTLB gather flushing, dynamic top growth, and hardware-info export.
