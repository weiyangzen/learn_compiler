# Research: sources/linux/drivers/infiniband/hw/mlx5/doorbell.c

## Purpose
This file manages user doorbell page pinning for mlx5 IB contexts. It maps a userspace virtual doorbell page to a DMA address, shares a pinned page across multiple doorbells in the same process, and unmaps it when the last reference is dropped.

## Important APIs/Data Structures
- `struct mlx5_ib_user_db_page` tracks one pinned user page: list node, `ib_umem`, page-aligned user virtual address, reference count, owning `mm_struct`, and DMA mapping.
- `mlx5_ib_db_map_user()` pins or reuses a page and fills `struct mlx5_db` with the DMA address and private page pointer.
- `mlx5_ib_db_unmap_user()` decrements the page reference count and releases the page, mm reference, and `ib_umem` at zero.

## Control Flow
Mapping serializes on `context->db_page_mutex`, searches `context->db_page_list` for the current process `mm` and page-aligned virtual address, and reuses it when found. If no page exists, it allocates a tracking object, pins one page with `ib_umem_get()`, grabs the current mm with `mmgrab()`, links the page into the context list, computes the DMA address plus in-page offset, stores the page in `db->u.user_page`, and increments the refcount. Unmapping takes the same mutex, decrements the refcount, and on zero removes the page from the list, drops the mm, releases the umem, and frees the object.

## Dependencies
The file depends on Linux `kref`/slab/mm scheduling headers, RDMA `ib_umem`, mlx5 IB context definitions, and the scatter-gather DMA address in `page->umem->sgt_append.sgt.sgl`.

## Integration Points
User CQ/QP creation paths call `mlx5_ib_db_map_user()` when a userspace doorbell record address is provided. CQ teardown and other object destruction paths call `mlx5_ib_db_unmap_user()` to drop their reference. The mapping lives in `mlx5_ib_ucontext`, so sharing is per RDMA user context and process mm.

## Risks
The lookup includes `current->mm`, which avoids accidentally sharing identical virtual addresses from different address spaces. Refcounting is manual and protected by the mutex; double unmap or missing unmap can underflow or leak pinned pages. DMA address extraction assumes the pinned one-page umem has a valid first SG entry.

## Test/Build Signals
Build coverage should catch `ib_umem_get()` signature or `struct mlx5_db` layout changes. Runtime validation should map two doorbells in the same page and confirm one pin with refcount reuse, unmap both and confirm the page is released, and verify mapping failures clean up allocation without leaving list entries.
