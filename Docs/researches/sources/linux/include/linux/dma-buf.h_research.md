# Research: sources/linux/include/linux/dma-buf.h

## Purpose
This header defines the DMA-BUF sharing framework API. It lets one driver export a buffer and other devices import, map, synchronize, and access that buffer through a common file-descriptor-backed object.

## Important APIs/Data Structures
`struct dma_buf_ops` is the exporter callback table for attach/detach, pin/unpin, map/unmap, release, CPU access, mmap, vmap/vunmap, and poll support. `struct dma_buf` stores size, file, attachments, reservation object, name, owner, ops, and private exporter data. `struct dma_buf_attachment` describes an importing device and cached mappings. `struct dma_buf_export_info` is used with `dma_buf_export()`.

## Control Flow
Exporters fill `DEFINE_DMA_BUF_EXPORT_INFO()` data and call `dma_buf_export()`, then optionally expose an fd with `dma_buf_fd()`. Importers call `dma_buf_get()`, `dma_buf_attach()`, map with `dma_buf_map_attachment()`, synchronize CPU access with begin/end calls when needed, and release via unmap, detach, and `dma_buf_put()`.

## Dependencies
The header depends on files, scatterlists, DMA mapping, dma-fence synchronization, reservation objects, wait queues, iosys maps, and PCI P2P DMA support.

## Integration Points
It is central to graphics, media, accelerator, and heterogeneous DMA sharing. It integrates with `dma-resv` fences for synchronization and with VFS file descriptors for userspace transfer of buffer ownership.

## Risks
Exporter callbacks must obey locking rules, especially dynamic mapping under the reservation lock. Cache coherency and CPU access direction are easy to misuse. Attachment mappings must be unmapped and detached exactly once.

## Test/Build Signals
Signals include exporter/importer build coverage, fd passing tests, attach/map/unmap failure handling, CPU access coherency tests, fence-based synchronization, mmap/vmap behavior, and leak detection on final `dma_buf_put()`.
