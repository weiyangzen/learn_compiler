# Research: sources/linux/include/xen/swiotlb-xen.h

## Purpose
`swiotlb-xen.h` declares Xen-specific DMA/SWIOTLB synchronization operations and the DMA mapping ops table used when Xen guests need bounce buffering or grant-aware DMA handling.

## Important APIs/data structures
- `xen_dma_sync_for_cpu()` synchronizes a DMA range before CPU access.
- `xen_dma_sync_for_device()` synchronizes a DMA range before device access.
- `xen_swiotlb_dma_ops` is the Xen DMA mapping operations table.

## Control flow
DMA users map buffers through Xen SWIOTLB ops, devices perform DMA, and callers use sync helpers around ownership transitions between device and CPU. The implementation is architecture-specific through included `asm/xen/swiotlb-xen.h`.

## Dependencies
The header includes generic `linux/swiotlb.h` and architecture Xen SWIOTLB definitions. It depends on `struct device`, `dma_addr_t`, `enum dma_data_direction`, and DMA mapping infrastructure.

## Integration points
It connects Linux DMA API users to Xen-safe address translation and bounce buffering, especially for guests where machine addresses visible to devices differ from guest physical addresses.

## Risks
Missing or wrong sync direction can cause stale data or corruption. Devices with addressing limits depend on the ops table being installed before DMA mappings are made.

## Test/build signals
Build coverage comes from Xen DMA setup and driver DMA call sites. Runtime signals include working DMA on Xen guests, absence of data corruption under streaming DMA, and expected use of `xen_swiotlb_dma_ops`.
