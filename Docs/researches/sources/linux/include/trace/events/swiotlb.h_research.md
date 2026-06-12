# Research: sources/linux/include/trace/events/swiotlb.h

## Purpose
This header defines the `swiotlb_bounced` tracepoint for SWIOTLB bounce-buffer diagnostics. It records devices and DMA ranges that require software bounce buffering.

## Important APIs/data structures
The generated API is `trace_swiotlb_bounced(struct device *dev, dma_addr_t dev_addr, size_t size)`. The event records device name, DMA mask, device DMA address, transfer size, and whether bouncing is forced. It uses `dev_name(dev)`, `dev->dma_mask`, and `is_swiotlb_force_bounce(dev)`.

## Control flow
DMA mapping/SWIOTLB code calls this tracepoint when a mapping is bounced through SWIOTLB. The tracepoint snapshots the device identity, effective mask, DMA address, size, and force/normal mode at the mapping event.

## Dependencies
The header includes `<linux/tracepoint.h>` and relies on `struct device`, `dma_addr_t`, and SWIOTLB force-bounce helpers being visible at call sites. The trace definition include is outside the guard.

## Integration points
The event integrates with DMA mapping code, SWIOTLB internals, tracingfs, perf, and BPF. It is useful for identifying devices whose DMA masks, IOMMU state, or force-bounce policy cause SWIOTLB use.

## Risks
The event can be high-volume for DMA-heavy devices and can expose device names and DMA addresses. A null `dev` would be unsafe because `dev_name()` and `dev->dma_mask` are used unconditionally. Consumers should distinguish forced bounce from normal addressability bounce.

## Test/build signals
Build signals include generated `swiotlb:swiotlb_bounced` metadata. Runtime signals include records during SWIOTLB mappings with correct device names, masks, sizes, and `FORCE` versus `NORMAL` labels.
