# Research: sources/linux/drivers/infiniband/core/umem_dmabuf.c

## Purpose

This file implements RDMA `ib_umem` support for memory imported from dma-buf file descriptors. It attaches RDMA devices to dma-bufs, maps and trims the exported scatterlist to the requested subrange, supports pinned and revocable pinned mappings, and releases the dma-buf attachment through the common `ib_umem_release()` path.

## Important APIs/Data Structures

- `struct ib_umem_dmabuf` extends `struct ib_umem` with a dma-buf attachment, mapped `sg_table`, first/last SG trimming metadata, pin state, revoke state, and optional driver revoke callback.
- `ib_umem_dmabuf_get()` imports a dma-buf fd and creates an unpinned dmabuf-backed umem.
- `ib_umem_dmabuf_map_pages()` maps the dma-buf attachment, narrows the SG list to `umem.address` and `umem.length`, stores the trimmed SG table in the embedded `ib_umem`, and waits on dma-reservation fences.
- `ib_umem_dmabuf_unmap_pages()` restores in-place SG modifications and unmaps the attachment.
- `ib_umem_dmabuf_get_pinned()`, `ib_umem_dmabuf_get_pinned_with_dma_device()`, and `ib_umem_dmabuf_get_pinned_revocable_and_lock()` create pinned variants.
- `ib_umem_dmabuf_revoke()`, `ib_umem_dmabuf_revoke_lock()`, `ib_umem_dmabuf_revoke_unlock()`, and `ib_umem_dmabuf_set_revoke_locked()` coordinate revocation.

## Control Flow

- The allocation helper checks `offset + size` overflow, gets the dma-buf from the fd, validates the requested range against `dmabuf->size`, allocates `ib_umem_dmabuf`, initializes the embedded `ib_umem`, and dynamically attaches to the dma-buf with selected attach ops.
- Page mapping requires the dma-buf reservation lock. The function rejects revoked objects, maps the attachment if not already mapped, computes page-aligned start/end, trims the first and last relevant SG entries in place, and points `umem.sgt_append.sgt` at the first relevant SG entry.
- After mapping, it waits for `DMA_RESV_USAGE_KERNEL` fences so the exporter has completed migrations before RDMA hardware accesses the pages.
- Pinned allocation locks the reservation object, pins the dma-buf, maps pages, and either returns with the lock held for revocable setup or unlocks for ordinary pinned use.
- Revocation is called from dma-buf invalidate callbacks or explicit release. It invokes the driver callback once, unmaps pages, unpins the dma-buf, and marks the umem revoked under the reservation lock.
- Release revokes first, then detaches from and puts the dma-buf before freeing the wrapper.

## Dependencies

- Linux dma-buf APIs: `dma_buf_get`, `dma_buf_put`, `dma_buf_dynamic_attach`, `dma_buf_detach`, `dma_buf_map_attachment`, `dma_buf_unmap_attachment`, `dma_buf_pin`, and `dma_buf_unpin`.
- DMA reservation APIs provide locking and fence waiting through `dma_resv_lock`, `dma_resv_unlock`, `dma_resv_assert_held`, and `dma_resv_wait_timeout`.
- RDMA `ib_umem` helpers provide the common memory object, page-count calculation, access flag handling, and release dispatch.
- The file imports the `DMA_BUF` namespace for exported dma-buf symbols.

## Integration Points

- RDMA drivers that support dma-buf registration can call these helpers instead of pinning process virtual memory.
- Revocable pinned mappings integrate with dma-buf exporter invalidation through `dma_buf_attach_ops.invalidate_mappings`.
- The embedded `ib_umem.sgt_append.sgt` gives downstream RDMA code a normal SG view even though the backing memory is owned by a dma-buf exporter.
- `ib_umem_dmabuf_get_pinned_with_dma_device()` permits callers to attach with a DMA device distinct from `ib_device->dma_device`.

## Risks

- `ib_umem_dmabuf_map_pages()` edits SG DMA address and length fields in place and must restore them exactly during unmap; mismatched trimming corrupts the exporter-provided table for later users.
- All mapping, unmapping, and revocation paths require the dma-buf reservation lock. Missing the lock would race exporter migration or invalidation.
- Revocation semantics require driver cooperation: the registered callback must stop hardware access before returning, and keys must not be prematurely reused while old access can still exist.
- Fence wait failures or timeouts after a successful map leave the mapped table present, so callers must handle retry and release paths carefully.

## Test/Build Signals

- Build signal: the file requires dma-buf namespace imports and exported symbols for dmabuf map/get/revoke/release helpers.
- Runtime signal: registering an MR from a dma-buf fd should attach, map only the requested subrange, and deregister with `dma_buf_unmap_attachment`, detach, and put called.
- Revocation signal: exporter invalidation should invoke the driver callback once, unmap pages, unpin the dma-buf, and make future map attempts fail with `-EINVAL`.
- Error-path signal: oversized ranges, bad fds, attach failures, pin failures, and fence timeouts must unwind without leaking dma-buf references or reservation locks.
