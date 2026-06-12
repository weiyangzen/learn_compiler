# Research: sources/linux/drivers/infiniband/hw/mlx4/srq.c

## Purpose
`srq.c` implements mlx4 shared receive queue support for the RDMA provider. It creates and destroys hardware SRQs, posts receive work requests, arms limit notifications, queries SRQ attributes, and translates mlx4 SRQ events into RDMA core events.

## Important APIs/Data Structures
- Public provider callbacks are `mlx4_ib_create_srq()`, `mlx4_ib_modify_srq()`, `mlx4_ib_query_srq()`, `mlx4_ib_destroy_srq()`, and `mlx4_ib_post_srq_recv()`.
- `mlx4_ib_free_srq_wqe()` returns a completed WQE index to the SRQ free list.
- `struct mlx4_ib_srq` contains the RDMA `ib_srq`, mlx4 hardware SRQ (`msrq`), doorbell, MTT, buffer or user memory, WRID array, lock, and free-list head/tail counters.
- WQE layout uses `struct mlx4_wqe_srq_next_seg` followed by `struct mlx4_wqe_data_seg` entries.

## Control Flow
Creation accepts only basic and XRC SRQs, validates requested WR and SGE counts against device caps, rounds the WQE count and descriptor size, then either pins userspace memory and maps a user doorbell or allocates kernel doorbell/buffer/WRID storage. Kernel SRQs initialize a linked free list of WQEs and invalid LKeys. The path then creates an MTT, writes memory translation entries, chooses CQ/XRCD identifiers, calls `mlx4_srq_alloc()`, installs `mlx4_ib_srq_event()`, and returns the SRQ number to userspace when requested.

Modification rejects resizing and only supports `IB_SRQ_LIMIT`, which arms the hardware SRQ under the SRQ mutex. Query calls `mlx4_srq_query()` and reports the limit watermark, max WRs, and max SGEs. Destruction frees the hardware SRQ, MTT, doorbell, buffer or user mappings, WRID array, and user memory. Posting receive WRs locks the SRQ, rejects internal-error state, checks SGE limits and free-list exhaustion, fills data segments, updates WRIDs/head, advances the WQE counter, uses a write barrier, and updates the doorbell record.

## Dependencies
The file depends on mlx4 core SRQ/QP primitives, mlx4 MTT and buffer helpers, RDMA core SRQ/uverbs APIs, `mlx4_ib.h`, mlx4 userspace ABI structures, DMA-backed user memory through `ib_umem`, and doorbell mapping helpers shared with QP/CQ code.

## Integration Points
QP and CQ code consume SRQ numbers and call `mlx4_ib_free_srq_wqe()` when receive completions release SRQ WQEs. RDMA core invokes the create/modify/query/destroy/post callbacks through the mlx4 device ops. XRC SRQs integrate with XRC domains and optional CQs from the SRQ init attributes. The event callback reports `IB_EVENT_SRQ_LIMIT_REACHED` and `IB_EVENT_SRQ_ERR` to userspace/kernel event handlers.

## Risks
The SRQ free list uses head/tail indices under a spinlock and assumes WQE indices returned by completions are valid. Doorbell ordering depends on `wmb()` before writing `srq->db.db`. Userspace and kernel SRQs have distinct cleanup paths; failures after MTT or doorbell setup must unwind exactly once. Resizing is explicitly unsupported, so callers relying on `IB_SRQ_MAX_WR` will fail. Internal device-error handling rejects normal posts but still requires cleanup paths to remain usable.

## Test/Build Signals
Build signals include successful compilation against mlx4 SRQ and uverbs ABI helpers. Runtime signals include basic and XRC SRQ creation from kernel and userspace, invalid size/type rejection, receive posting and completion reuse, limit arming and limit-reached events, catastrophic SRQ error events, query results matching created capacity, and leak-free teardown after failures at user memory, MTT, doorbell, and hardware allocation stages.
