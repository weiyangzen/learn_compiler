# Research: sources/linux/drivers/xen/grant-dma-ops.c

## Purpose
This file implements Xen grant-based DMA mapping operations for frontend devices, especially virtio devices in Xen guests. It encodes grant references as DMA addresses so a backend domain can access frontend memory through Xen grants rather than unrestricted physical DMA.

## Important APIs and Data Structures
`struct xen_grant_dma_data` records the backend domain and whether the device has become unusable after a failed revoke. An xarray maps `struct device *` to this data. `xen_grant_dma_ops` implements alloc/free, page alloc/free, map/unmap phys, map/unmap sg, and DMA mask support. Helpers `grant_to_dma()` and `dma_to_grant()` encode/decode grant refs using the high DMA address bit.

## Control Flow
Setup discovers the backend domain from DT `iommus`/`iommu-map` properties or defaults to dom0 for selected non-initial-domain cases, stores device data, and installs `dev->dma_ops`. Allocation creates pages, allocates a consecutive grant-reference sequence, grants each page to the backend, and returns an encoded DMA address. Map operations grant existing physical pages and encode the first grant plus offset. Unmap/free paths end foreign access for each grant and free the sequence; if a grant remains in use, the device is marked broken.

## Dependencies
The file depends on Xen grant-table APIs, Xen page/GFN helpers, DMA map ops, OF parsing, PCI RID mapping, virtio restricted-memory hooks, xarray storage, and Linux page/scatterlist helpers.

## Integration Points
`xen_virtio_restricted_mem_acc()` is called by virtio integration to decide whether to use restricted-memory grant DMA. The DT binding is supported by `grant-dma-iommu.c`. The grant allocation and revocation backend is `grant-table.c`.

## Risks
Grant revocation can fail if the backend still maps a grant; the code then marks the device broken and refuses further use. DMA addresses are synthetic and require a 64-bit DMA mask. MMIO mappings are rejected. Correct backend domain discovery is essential, and fallback to dom0 only applies under specific guest/config conditions.

## Test and Build Signals
Build signals include `CONFIG_XEN`, DMA map ops, virtio, OF, and PCI support as configured. Runtime signals include virtio devices selecting restricted memory access, `dev->dma_ops` pointing at grant ops, successful grant allocation for DMA buffers and sg lists, clean unmap/free without broken-device alerts, and backend-visible DMA addresses with the high bit set.
