# Research: sources/linux/drivers/infiniband/hw/mlx4/doorbell.c

## Purpose
This file maps and unmaps userspace doorbell pages for mlx4 user CQs/QPs and shares a pinned page among doorbells in the same ucontext.

## Important APIs/data structures
- `struct mlx4_ib_user_db_page` tracks one pinned userspace page, its base virtual address, reference count, and list membership.
- `mlx4_ib_db_map_user()` pins or reuses a page and fills `struct mlx4_db` with the DMA address plus page offset.
- `mlx4_ib_db_unmap_user()` drops a reference and releases the pinned umem when the last doorbell on that page is unmapped.

## Control flow
Mapping locks `context->db_page_mutex`, searches `db_page_list` for the page-aligned user virtual address, and reuses it if present. Otherwise it allocates a page record, pins one page with `ib_umem_get()`, adds it to the list, sets the DMA address in the db object, stores the page pointer, increments the reference count, and unlocks. Unmapping locks the same mutex, decrements the refcount, and when it reaches zero removes the page record, releases umem, frees the record, and unlocks.

## Dependencies
The file depends on RDMA uverbs context conversion, `ib_umem_get()`/`ib_umem_release()`, scatterlist DMA address access, mlx4 provider ucontext fields, mutexes, and list helpers.

## Integration points
`cq.c` calls these helpers for userspace CQ doorbells. Other mlx4 user object creation paths can reuse the same doorbell page cache through the shared ucontext list.

## Risks
The DMA address is taken from the first scatterlist entry and assumes the pinned page maps as expected. Refcounting is protected by the ucontext mutex; callers must unmap exactly once for each successful map. Page records are keyed by page-aligned virtual address, so invalid or non-page-resident user addresses fail during umem pinning.

## Test/build signals
Build validates `mlx4_db` and ucontext layouts. Runtime signals include multiple objects sharing one pinned doorbell page, correct release after the final unmap, and userspace CQ/QP creation failing cleanly on invalid doorbell addresses.
