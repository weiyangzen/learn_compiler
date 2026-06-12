# Research: sources/linux/drivers/infiniband/core/uverbs_std_types_dmabuf.c

## Purpose

`uverbs_std_types_dmabuf.c` implements a uverbs object that exports an RDMA mmap entry as a dma-buf file descriptor. It provides peer-to-peer dma-buf mapping backed by provider physical vector information and handles revocation when the uobject or driver-owned mmap entry goes away.

## Important APIs and Data Structures

The main handler is `UVERBS_METHOD_DMABUF_ALLOC`. The dma-buf operation table `uverbs_dmabuf_ops` supplies `attach`, `map_dma_buf`, `unmap_dma_buf`, `pin`, `unpin`, and `release`. Object teardown is handled by `uverbs_dmabuf_fd_destroy_uobj()`.

Important structures include `ib_uverbs_dmabuf_file`, `dma_buf`, `dma_buf_attachment`, `dma_resv`, `rdma_user_mmap_entry`, `dma_buf_phys_vec`, and the provider pointer returned by `mmap_get_pfns()`.

## Control Flow

Allocation reads a page offset, resolves it to a `rdma_user_mmap_entry` through provider `pgoff_to_mmap_entry()`, and asks the provider for PFNs with `mmap_get_pfns()`. It exports a dma-buf with `dma_buf_export()`, initializes refcount/completion/list state, and links the object into the mmap entry's dma-buf list unless the entry has already been removed. On success the uobject's file object points at the dma-buf file and the create is finalized.

Attach rejects non-peer-to-peer attachments. Map requires the reservation lock, rejects revoked dma-bufs, builds an SG table from the physical vector, and takes a kref. Unmap frees the SG table and drops the kref. Destroy marks the dma-buf revoked under the mmap entry lock and dma-resv lock, removes it from the entry list, invalidates mappings, waits for reservation bookkeeping, drops the kref, waits for all DMA unmaps, and releases the mmap entry reference.

## Dependencies

The file depends on dma-buf mapping APIs, PCI P2PDMA, dma-resv, `rdma/uverbs_std_types.h`, `rdma_core.h`, and `uverbs.h`. It imports the `DMA_BUF` namespace. Provider dependencies are `pgoff_to_mmap_entry` and `mmap_get_pfns`.

## Integration Points

The object is FD-backed and integrated into the uAPI through `uverbs_def_obj_dmabuf[]`. The resulting dma-buf FD can be passed to consumers that support peer-to-peer DMA. The object is tightly coupled to RDMA mmap entries and provider reset/removal logic that revokes outstanding mappings.

## Risks

Revocation and in-flight DMA unmap synchronization are the highest-risk areas. The reservation lock must protect map and revoke state. The kref/completion must wait for all mapped SG tables to be unmapped before the provider backing can disappear. Attach requires peer-to-peer because normal system-memory dma-buf semantics are not provided.

## Test and Build Signals

Build requires dma-buf namespace availability and provider ops. Runtime tests should allocate from valid and invalid mmap offsets, map and unmap from P2P-capable consumers, attempt non-P2P attach, revoke while mapped, close during failed allocation, and remove a provider while dma-bufs remain open.
