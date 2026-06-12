# Research: sources/linux/include/rdma/ib_umem.h

## Purpose
`ib_umem.h` defines RDMA user memory registration state and APIs for pinned user pages and dma-buf backed memory. It provides helpers for page offsets, DMA addresses, page-size selection, contiguity checks, and release paths.

## Important APIs/Data Structures
- `struct ib_umem` stores device, owning mm, IOVA, length, user address, DMA attributes, writable/ODP/dma-buf flags, and scatter-gather append table.
- `struct ib_umem_dmabuf` extends `ib_umem` with DMA-buf attachment, SG table, first/last scatterlist trimming metadata, revoke callback/private data, and pinned/revoked flags.
- Inline helpers compute user offset, starting DMA address, DMA offset for a page size, number of DMA blocks/pages, best page size by page-offset mask, and contiguity.
- With `CONFIG_INFINIBAND_USER_MEM`, APIs register/release user memory, copy from it, find best page size, acquire/map/unmap/release dma-buf memory, and manage revoke locking.
- Without user memory support, stubs return `-EOPNOTSUPP` or no-op.

## Control Flow
RDMA user verbs paths call `ib_umem_get()` or dma-buf acquisition helpers to pin or attach memory for device DMA. Providers inspect SG/DMA layout and choose a hardware page size. On teardown or revoke, pages are unmapped/released and callbacks may invalidate device mappings.

## Dependencies
The header depends on Linux scatterlist support, page macros, DMA-buf types, error helpers for stubs, and forward declarations for RDMA devices and DMA attach ops.

## Integration Points
This is the core memory-registration bridge between user virtual memory, DMA mapping, and RDMA memory regions. It is consumed by uverbs, provider MR setup, dma-buf import paths, and ODP through `ib_umem_odp.h`.

## Risks
Pinned-memory lifetime, mm ownership, DMA mapping, and revoke ordering are security- and stability-sensitive. Page-size helpers assume power-of-two page sizes and valid SG DMA addresses. dma-buf revoke locking must prevent concurrent device access after revocation. Stub behavior must be handled by callers in configs without user memory.

## Test/Build Signals
Signals include builds with and without `CONFIG_INFINIBAND_USER_MEM`, MR registration and deregistration tests, dma-buf map/unmap/revoke tests, best-page-size selection against provider bitmaps, and leak checks for pinned pages and SG tables.
