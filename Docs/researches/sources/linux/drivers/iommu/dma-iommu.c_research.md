# Research: sources/linux/drivers/iommu/dma-iommu.c

## Purpose

This file is the generic glue layer between the Linux DMA API and IOMMU API. It manages per-domain DMA cookies, IOVA allocation and reservation, deferred IOTLB flush queues, DMA mapping and unmapping for physical buffers and scatterlists, coherent/noncontiguous allocations, SWIOTLB bounce handling, MSI remapping, and newer explicit DMA-IOVA link/sync/unlink workflows.

## Important APIs/Data Structures

- `struct iommu_dma_cookie` stores the `iova_domain`, MSI remap list, flush queue state, timer, flush counters, and queue tuning options.
- `struct iova_fq` and `struct iova_fq_entry` implement per-CPU or single deferred free queues for IOVAs and page freelists.
- Public functions include `iommu_get_dma_cookie()`, `iommu_put_dma_cookie()`, `iommu_dma_init_fq()`, `iommu_setup_dma_ops()`, `iommu_dma_map_phys()`, `iommu_dma_unmap_phys()`, `iommu_dma_map_sg()`, `iommu_dma_unmap_sg()`, `iommu_dma_alloc()`, and MSI helpers.
- Explicit IOVA APIs include `dma_iova_try_alloc()`, `dma_iova_link()`, `dma_iova_sync()`, `dma_iova_unlink()`, and `dma_iova_destroy()`.

## Control Flow

DMA-capable IOMMU domains first receive a DMA cookie, then `iommu_setup_dma_ops()` initializes the IOVA domain using the smallest supported page size, aperture and DMA range constraints, PCI windows, reserved IOMMU regions, and optional flush queue support. Mapping a physical buffer may bounce through SWIOTLB for untrusted or unsafe unaligned buffers, performs cache maintenance for non-coherent devices, allocates a suitably aligned IOVA, and calls `iommu_map()`. Unmap reverses that by translating IOVA to physical address when needed, synchronizing for CPU, unmapping fast, syncing IOTLB unless queued, freeing/batching IOVA, and releasing SWIOTLB state.

Scatterlist mapping modifies the SG list in place to align offsets and lengths to IOMMU granules, handles PCI P2PDMA cases, reserves one contiguous IOVA span, maps the SG through the IOMMU driver, then finalizes DMA-visible segments with segment-boundary and max-size coalescing. Allocation paths either allocate noncontiguous pages and remap them into kernel VA space or allocate contiguous/direct pages for atomic and forced-contiguous cases, then map them into IOVA space. MSI helpers allocate one IOVA page per doorbell page and store the IOVA in the MSI descriptor.

## Dependencies

The file depends on the IOMMU core, IOVA allocator/cache, DMA direct/map ops, SWIOTLB, PCI/P2PDMA, OF and ACPI/IORT reserved regions, MSI descriptors, scatterlist helpers, VM/vmap helpers, cache-maintenance architecture hooks, and generic IOMMU page-list helpers from `iommu-pages.h`.

## Integration Points

- IOMMU drivers call `iommu_dma_get_resv_regions()` from their `get_resv_regions` callbacks, as ARM SMMU and Exynos do in this subset.
- The DMA mapping layer uses these functions when `dev->dma_iommu` is enabled by `iommu_setup_dma_ops()`.
- IOMMU domain ops such as `map_pages`, `unmap_pages`, `flush_iotlb_all`, `iotlb_sync`, `iova_to_phys`, `iommu_map_sg`, `iommu_sync_map`, and `iommu_unmap_fast` are central dependencies.
- MSI composition code calls `iommu_dma_sw_msi()` to install IOMMU-visible doorbell IOVAs.

## Risks

The scatterlist path relies on reversible in-place mutation of offsets, lengths, and DMA fields; failures must pass through restore/invalidate paths to avoid corrupting caller state. Deferred flush queues require strict memory ordering between page-table updates, flush counters, and queued frees. SWIOTLB handling for untrusted devices must zero padding so devices cannot observe stale kernel data. IOVA aperture, DMA range, PCI window, and reserved-region calculations determine what addresses devices can reach; mistakes can create hard-to-debug DMA failures or isolation gaps. Explicit DMA-IOVA APIs require callers to sync after linking and unlink before freeing unless using destroy.

## Test/Build Signals

Build coverage requires `CONFIG_IOMMU_DMA`, plus optional SWIOTLB, PCI, P2PDMA, ACPI IORT, OF IOMMU, and VMAP support. Runtime signals include successful `iova_cache_get()` at arch init, no warnings about incompatible DMA ranges, correct fallback from DMA_FQ to strict DMA when unsupported, stable map/unmap of single and SG buffers, no IOVA leaks under stress, and correct MSI delivery with remapped doorbells. Stress tests should cover non-coherent devices, untrusted PCI devices, unaligned buffers, large SG lists, forced DAC behavior, and kdump deferred attach.
