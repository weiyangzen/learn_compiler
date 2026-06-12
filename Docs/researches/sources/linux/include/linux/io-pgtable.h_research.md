# Research: sources/linux/include/linux/io-pgtable.h

## Purpose
This header defines the low-level I/O page-table allocator interface used by IOMMU drivers. It abstracts page-table formats, configuration, map/unmap/translate operations, TLB flush hooks, and backend initialization functions.

## Important APIs/Data Structures
`enum io_pgtable_fmt` lists supported backends including ARM LPAE stage 1/2, ARM v7s, Mali LPAE, Apple DART, and DART2. `struct iommu_flush_ops` supplies `tlb_flush_all`, `tlb_flush_walk`, and `tlb_add_page`. `struct io_pgtable_cfg` carries quirks, supported page sizes, address widths, coherency, TLB callbacks, optional custom alloc/free hooks, and backend-private output config. `struct io_pgtable_ops` exposes `map_pages`, `unmap_pages`, `iova_to_phys`, optional `pgtable_walk`, and dirty tracking. `struct io_pgtable` wraps format, cookie, config, and ops.

## Control Flow
IOMMU drivers call `alloc_io_pgtable_ops(fmt, cfg, cookie)` to obtain a table-specific ops table. The backend may adjust `cfg`, then the driver calls mapping operations through `io_pgtable_ops`. TLB maintenance is routed through inline wrappers that check whether callbacks are present before invoking them with the stored cookie. `free_io_pgtable_ops()` releases the ops after the caller has stopped live hardware use.

## Dependencies
The header includes `linux/bitops.h` and `linux/iommu.h`, relying on IOMMU protection flags, IOTLB gather state, dirty bitmap types, devices, GFP flags, and physical address types.

## Integration Points
Architecture and vendor IOMMU drivers use this interface to share page-table format implementations while exposing common `iommu_domain_ops`. Backends are registered through external `io_pgtable_*_init_fns` symbols.

## Risks
Incorrect quirks or address widths produce invalid hardware tables. TLB callbacks can run in atomic context and must not sleep. Custom allocators are backend-capability dependent and must return zeroed, DMA-mappable memory suitable for `virt_to_phys()`. Freeing ops while hardware can still walk tables risks stale TLB or page-table use.

## Test/Build Signals
Build signals include successful compilation of each enabled backend init function. Functional tests should exercise map/unmap with multiple page sizes, conflicting mappings with and without `IO_PGTABLE_QUIRK_NO_WARN`, dirty tracking, and TLB gather behavior.
