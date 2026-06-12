# Research: sources/linux/drivers/infiniband/hw/mlx5/cq.c

## Purpose
This file implements mlx5 completion queue handling for RDMA verbs. It creates and destroys user and kernel CQs, polls hardware and software completions, converts mlx5 CQEs into `struct ib_wc`, arms CQs for notifications, supports CQ resize/moderation, and cleans CQEs associated with reset QPs or SRQs.

## Important APIs/Data Structures
- `mlx5_ib_create_user_cq()` and `mlx5_ib_create_cq()` create user-backed and kernel-backed CQs.
- `mlx5_ib_destroy_cq()`, `mlx5_ib_pre_destroy_cq()`, and `mlx5_ib_post_destroy_cq()` split hardware destruction from user/kernel resource cleanup.
- `mlx5_ib_poll_cq()` polls soft completions, hardware CQEs, or flush completions during internal device error.
- `mlx5_ib_arm_cq()` programs CQ notification doorbells and reports missed software completions.
- `mlx5_ib_resize_cq()` handles user UMEM resize or kernel fragment-buffer resize.
- `mlx5_ib_modify_cq()` sets CQ moderation when firmware supports it.
- `mlx5_ib_cq_clean()` and `__mlx5_ib_cq_clean()` remove CQEs for a QP/SRQ during reset cleanup.
- `mlx5_ib_generate_wc()` appends software-generated completions and schedules completion notification work.

## Control Flow
CQ polling takes `cq->lock`, drains queued software WCs first, and then repeatedly calls `mlx5_poll_one()` until the requested count is reached or no software-owned CQE exists. `mlx5_poll_one()` checks ownership, handles resize CQEs, locates the QP by QPN, and dispatches request, response, error, and signature-error CQE formats into RDMA work completions. Creation validates requested size and flags, rounds entries to a power-of-two ring with one spare entry, maps user UMEM and doorbell records or allocates kernel fragments and DB records, fills the `create_cq_in` mailbox, gets an EQ number, and calls mlx5 core CQ creation. Resize builds a `modify_cq_in` mailbox, switches user UMEM immediately after firmware success, or copies owned CQEs into the new kernel buffer after receiving a resize CQE.

## Dependencies
The file depends on RDMA core CQ, WC, UMEM, uverbs, and cache APIs; mlx5 core CQ, command, fragment buffer, and doorbell helpers; mlx5 IB QP/SRQ internals; and UAPI structures for create/resize CQ commands. It also uses xarray-protected signature MR state for signature error completions.

## Integration Points
The CQ ops are wired into the mlx5 IB device through operations defined elsewhere. QP and SRQ code rely on CQ cleaning, polling updates QP work-queue tails, and user CQ creation calls `mlx5_ib_db_map_user()` from `doorbell.c`. DEVX also has a separate CQ path, but this file handles normal verbs CQs. Uverbs definitions add the mlx5-specific CQ create UAR index attribute.

## Risks
CQ ring ownership and consumer index updates require memory barriers; incorrect ordering can expose stale or skipped CQEs. Error CQE handling updates QP tails and UMR recovery state, so wrong QP lookup or opcode interpretation can corrupt queue state. Resize has separate user/kernel flows and must not leak old buffers or UMEM on failures. Software completions are generated from atomic context and require `GFP_ATOMIC`; notification flags must be updated under the CQ lock. CQ cleanup rewrites ring entries and owner bits, which is fragile around wraparound.

## Test/Build Signals
Build signals include successful compilation against mlx5 CQ command layouts and uverbs CQ attribute definitions. Runtime tests should cover user CQ create/destroy, kernel CQ create/destroy, polling send and receive completions, error CQE mapping to `ib_wc` statuses, CQ moderation, CQ resize, software WC generation, and cleanup after QP reset or SRQ WQE release.
