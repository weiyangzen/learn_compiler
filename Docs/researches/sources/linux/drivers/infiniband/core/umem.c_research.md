# Research: sources/linux/drivers/infiniband/core/umem.c

## Purpose

This file implements the core pinned userspace memory helper for RDMA memory registration. It pins user pages, accounts them against `RLIMIT_MEMLOCK`, builds an append scatter-gather table, DMA maps that table for an RDMA device, chooses compatible hardware page sizes, and releases or copies from the pinned memory later.

## Important APIs/Data Structures

- `struct ib_umem` represents a user memory region, including device, address, length, IOVA, writability, owning mm, DMA attributes, and append SG table.
- `ib_umem_get()` is the main pin-and-map entry point for non-ODP memory.
- `ib_umem_release()` dispatches to dmabuf or ODP release helpers when needed, otherwise unmaps, unpins, updates locked-page accounting, drops the mm reference, and frees the `ib_umem`.
- `ib_umem_find_best_pgsz()` determines the largest usable hardware page size from a bitmap while preserving virtual-to-physical alignment constraints.
- `ib_umem_copy_from()` copies bytes from the SG table backing an `ib_umem` into a kernel buffer.
- `__ib_umem_release()` is the local unmap/unpin/free helper shared by normal release and error unwind.

## Control Flow

- `ib_umem_get()` first rejects address/size overflows, callers without mlock permission, and `IB_ACCESS_ON_DEMAND`, then allocates and initializes an `ib_umem`.
- It grabs `current->mm`, allocates a temporary page pointer array, validates the number of pages, and charges `mm->pinned_vm` unless the caller has `CAP_IPC_LOCK`.
- The function pins pages in bounded chunks with `pin_user_pages_fast()`, adds each chunk to `sgt_append` with `sg_alloc_append_table_from_pages()`, and reschedules between chunks when needed.
- After all pages are pinned, `ib_dma_map_sgtable_attrs()` maps the SG table with coherent or weak-ordering DMA attributes based on access flags. Any failure unpins already pinned pages and reverses accounting.
- `ib_umem_find_best_pgsz()` walks DMA SG entries, detects physical discontinuities, combines virtual and DMA address mismatch bits into a mask, and returns the largest supported page size that does not cross incompatible boundaries. ODP memory is handled as a fixed page-shift case.
- Release unmaps DMA first when requested, unpins pages with dirty marking if the region was writable, frees the SG append table, decrements `pinned_vm`, drops the mm, and frees the object.

## Dependencies

- Linux memory-management APIs: `pin_user_pages_fast`, `unpin_user_page_range_dirty_lock`, `unpin_user_pages_dirty_lock`, `mmgrab`, `mmdrop`, `rlimit`, and `CAP_IPC_LOCK`.
- DMA mapping APIs: `ib_dma_map_sgtable_attrs`, `ib_dma_unmap_sgtable_attrs`, `DMA_ATTR_REQUIRE_COHERENT`, and `DMA_ATTR_WEAK_ORDERING`.
- Scatterlist append-table helpers construct and copy from the memory layout.
- `uverbs.h` and RDMA headers provide `ib_access_writable()`, `ib_umem_num_pages()`, `ib_umem_offset()`, and the dmabuf/ODP type conversions used during release.

## Integration Points

- RDMA driver `reg_user_mr` implementations consume `ib_umem_get()` and typically call `ib_umem_find_best_pgsz()` before programming hardware page tables.
- `ib_umem_release()` is the common release surface for normal pinned memory, dmabuf-backed memory, and ODP memory.
- The memory-accounting path integrates with process `RLIMIT_MEMLOCK` and `mm->pinned_vm`, so userspace registration failures may reflect process limits rather than RDMA hardware errors.
- DMA attributes reflect RDMA access flags, including relaxed ordering.

## Risks

- Long-term GUP pins are sensitive to memory-management changes. Missing accounting or unpinning can leak locked memory; overzealous dirty marking can degrade performance.
- Address arithmetic is explicitly overflow checked in `ib_umem_get()` and should remain so for any ABI expansion that passes user-controlled ranges.
- `ib_umem_find_best_pgsz()` relies on correct SG DMA lengths and contiguity; drivers that skip it or pass wrong IOVA values can program invalid hardware mappings.
- The release path must dispatch dmabuf and ODP regions before normal SG unpinning, since those object types do not have the same ownership model.

## Test/Build Signals

- Build signal: exported symbols `ib_umem_get`, `ib_umem_release`, `ib_umem_find_best_pgsz`, and `ib_umem_copy_from` resolve for RDMA driver modules.
- Runtime signal: registering and deregistering user MRs changes `mm->pinned_vm` during the lifetime of the MR and returns it to the original value after release.
- Error-path signal: invalid ranges, zero-page regions, excessive `RLIMIT_MEMLOCK`, failed GUP, SG allocation failure, and DMA map failure should all unwind without leaked pins.
- Page-size signal: MRs over contiguous and fragmented memory should select page sizes consistent with the device bitmap and virtual/DMA alignment.
