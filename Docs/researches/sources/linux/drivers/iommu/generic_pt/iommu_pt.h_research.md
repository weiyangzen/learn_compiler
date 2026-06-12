# Research: sources/linux/drivers/iommu/generic_pt/iommu_pt.h

## Purpose
This header is the shared templated implementation of IOMMU-domain page-table operations for all generic page-table formats. It generates format-prefixed map, unmap, iova-to-phys, dirty tracking, info, deinit, init, and hardware-info functions.

## Important APIs/Data Structures
Important generated APIs include `pt_iommu_<fmt>_init()`, `<fmt>_map_range`, `<fmt>_unmap_range`, `<fmt>_iova_to_phys`, `<fmt>_read_and_clear_dirty`, `<fmt>_get_info`, and `<fmt>_deinit`. Core structures include `struct pt_iommu_map_args`, `struct pt_unmap_args`, `struct pt_iommu_dirty_args`, and `struct pt_iommu_collect_args`. It uses `struct pt_common`, `struct pt_range`, `struct pt_state`, and format-provided `pt_write_attrs`.

## Control Flow
Mapping validates ranges and physical address width, converts IOMMU protections to descriptor bits, selects the best page size, grows the top table if dynamic-top is enabled, allocates lower tables, handles races with atomic table installs, replaces empty/table ranges with leaves, and flushes page-table writes when needed. Unmap walks ranges, clears leaves, frees fully covered lower tables, and gathers IOTLB/free-list state. Dirty tracking walks leaves, records dirty spans, optionally clears D bits, and queues flushes.

## Dependencies
It depends on `pt_iter.h`, format contract functions/macros, Linux IOMMU APIs, `iommu-pages.h`, DMA mapping helpers, and driver callbacks for dynamic top updates and locking.

## Integration Points
Every `fmt/iommu_*.c` source includes this file through `iommu_template.h`. The generated `struct pt_iommu_ops` is consumed by drivers through `struct pt_iommu`. Domain ops are exported in the `GENERIC_PT_IOMMU` namespace.

## Risks
Concurrency is subtle: table installs race intentionally, dynamic-top updates require driver locking, and DMA-incoherent mode uses software bits to coordinate cache flush visibility. Partial unmap of large leaves returns the whole leaf size. Unsupported feature/config combinations are rejected at init.

## Test/Build Signals
KUnit exercises map/unmap, top growth, dirty paths, page-size selection, and direct format API behavior. Build success across all selected formats verifies the template contract. Runtime driver integration must provide `change_top`, `get_top_lock`, and `iommu_device` when feature flags require them.
