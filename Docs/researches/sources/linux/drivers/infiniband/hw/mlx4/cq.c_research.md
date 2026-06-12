# Research: sources/linux/drivers/infiniband/hw/mlx4/cq.c

## Purpose
This file implements mlx4 completion queue creation, resizing, destruction, polling, arming, error CQE translation, software flush completions, and CQ cleanup for reset QPs.

## Important APIs/data structures
- `mlx4_ib_create_user_cq()` creates userspace CQs from udata buffer and doorbell addresses.
- `mlx4_ib_create_cq()` creates kernel CQs with driver-owned doorbells and buffers.
- `mlx4_ib_resize_cq()` swaps to a larger or smaller CQ buffer/umem through mlx4 core resize.
- `mlx4_ib_destroy_cq()` frees core CQ, MTT, doorbell, and buffer resources.
- `mlx4_ib_poll_cq()` and `mlx4_ib_poll_one()` decode hardware CQEs to `ib_wc`.
- `mlx4_ib_arm_cq()` rings the arm doorbell, and `mlx4_ib_cq_clean()` removes stale CQEs for a QPN.

## Control flow
Creation rounds requested CQEs to a power-of-two plus one, initializes locks/lists, maps or allocates doorbells, builds an MTT over user or kernel memory, and calls `mlx4_cq_alloc()`. Resize allocates a pending buffer/umem, asks hardware to resize, then either swaps immediately for userspace or copies outstanding kernel CQEs under the CQ lock. Polling locks the CQ, emits software flush completions if the device is in internal error, otherwise consumes owner-valid CQEs, handles resize CQEs, finds the QP, updates SQ/RQ/SRQ tails, maps opcodes and error syndromes to RDMA WC fields, fills RoCE/IB addressing metadata, and updates the consumer index. Cleanup scans pending CQEs backward and compacts entries not belonging to a reset QP.

## Dependencies
The file depends on mlx4 core CQ, QP, SRQ, MTT, buffer, doorbell, and UAR APIs; RDMA uverbs ABI; provider QP/CQ/SRQ wrappers; RDMA work-completion semantics; and CQE layout definitions from mlx4 headers.

## Integration points
The RDMA ops table outside this file uses these functions for CQ lifecycle and polling. QP and SRQ code depend on CQ lists and cleanup to handle reset/error paths. User doorbell mapping is delegated to `doorbell.c`.

## Risks
CQE owner-bit and resize handling are race-sensitive and require memory barriers. Userspace CQ creation has a capability-specific rejection when software CQ initialization is requested with a provided umem. Polling assumes QPs cannot disappear while the CQ lock protects removal. Error handling must correctly translate syndrome values or userspace sees misleading completions.

## Test/build signals
Build validates mlx4 CQE layouts and core APIs. Runtime signals include CQ creation returning a CQN to userspace, CQ resize preserving outstanding completions, `poll_cq` returning correct WC opcodes/status/metadata, arming delivering notifications, and QP reset cleaning not leaking CQEs.
