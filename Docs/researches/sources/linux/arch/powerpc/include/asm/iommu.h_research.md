# Research: sources/linux/arch/powerpc/include/asm/iommu.h

## Purpose
Defines the core PowerPC IOMMU/TCE table abstractions, allocation pools, and group/window management hooks. It is the primary architecture contract for DMA address translation on PPC64 and related platforms.

## Important APIs/Data Structures
- Page-size and alignment macros: `IOMMU_PAGE_SIZE_*`, `IOMMU_PAGE_ALIGN`, and `get_iommu_order()`.
- `struct iommu_table_ops` describes set/get/clear/flush/free behavior and optional userspace/VFIO exchange operations.
- `struct iommu_pool` models allocation subranges within a table.
- `struct iommu_table` stores TCE table geometry, allocation bitmaps, reserved ranges, userspace view, and ops.
- `struct iommu_table_group` and `struct iommu_table_group_ops` model multi-window grouping and ownership transfer.
- Exported APIs include table init/reserve/clear, group registration, device add, TCE exchange/kill helpers, and DMA mask helpers.

## Control Flow
- Platform code initializes an `iommu_table` with geometry and ops, then `iommu_init_table()` prepares allocation state.
- DMA mapping code allocates entries from per-table pools and programs TCEs through the selected `it_ops`.
- Group/window ops manage dynamic IOMMU windows and optional ownership transfer to userspace consumers such as VFIO.
- Optional IOMMU API hooks expose per-entry exchange and userspace views.

## Dependencies
- Depends on Linux DMA-map, device, spinlock, kref, list, and optional IOMMU API infrastructure.
- Integrates with PPC platform PCI and VIO code through specialized ops tables.

## Integration Points
- DMA mapping, VFIO/IOMMU userspace access, pSeries/VIO TCE programming, and PCI device attachment all use this header.
- Device `archdata` stores the table base for PPC64 devices.

## Risks
- This is a memory-translation core; bugs can corrupt DMA across the system.
- Multi-window ownership transfer is subtle and has security implications.
- Allocation pools, reserved ranges, and page-shift math must all stay coherent.

## Test/Build Signals
- Compile-time coverage is broad for PPC64 DMA/IOMMU builds.
- Runtime validation should include DMA map/unmap, reserved-range enforcement, VFIO exchange paths, and dynamic window creation/removal.
