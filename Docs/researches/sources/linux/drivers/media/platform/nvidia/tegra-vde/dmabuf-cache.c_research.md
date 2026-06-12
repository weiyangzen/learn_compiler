# Research: sources/linux/drivers/media/platform/nvidia/tegra-vde/dmabuf-cache.c

## Purpose
This file implements a small DMA-buf attachment cache for Tegra VDE. It avoids repeatedly attaching, mapping, and detaching the same DMA-bufs across decode jobs, with delayed unmap after last use.

## Important APIs/data structures
`struct tegra_vde_cache_entry` tracks DMA direction, attachment, delayed work, owning VDE, list node, SG table, optional IOVA, and reference count. Public functions map buffers, unmap one buffer, synchronously release idle entries, and release all entries.

## Control flow
`tegra_vde_dmabuf_cache_map` looks for an existing entry, cancels pending delayed unmap, upgrades direction to bidirectional when needed, and returns the cached address. If none exists, it attaches the DMA-buf, maps its SG table, optionally maps through the VDE IOMMU, creates a cache entry, and increments refcount. `tegra_vde_dmabuf_cache_unmap` decrements refcount and either releases immediately or schedules delayed release. Sync/all cleanup cancels delayed work and releases entries under the map lock.

## Dependencies
The code depends on the DMA-buf API, SG tables, delayed work, the VDE IOMMU helpers, and `vde->map_lock`/`vde->map_list` initialized by core driver code. It imports the `DMA_BUF` namespace.

## Integration points
V4L2 buffer setup uses this cache to obtain stable DMA addresses for source, destination, and reference buffers. If an IOMMU domain exists, returned addresses are IOVAs; otherwise they are physical DMA addresses from the first SG entry.

## Risks
Without IOMMU, sparse DMA regions are rejected, so userspace/importers must provide contiguous mappings. Delayed work races are handled under `map_lock`, but cleanup must call unmap-all to avoid pending work outliving the device. Reusing the same DMA-buf with different directions upgrades only the cached direction metadata, so coherency expectations should be reviewed when direction changes.

## Test/build signals
Build signal is `tegra-vde.o` link with DMA-buf namespace import. Runtime signals include successful repeated request decoding without attach churn, rejection of sparse non-IOMMU buffers, and empty `map_list` after device cleanup.
