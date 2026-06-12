# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_send.c

## Purpose
`dr_send.c` provides the low-level send path used by software steering to program ICM memory, modify-header actions, patterns, and argument objects. It creates an internal CQ/QP/MR send ring, formats RDMA write/read and flow-table-access WQEs, tracks completions, and exposes helper APIs used by matcher, rule, STE, action, and pattern code.

## Important APIs/Data Structures
- Public lifecycle APIs are `mlx5dr_send_ring_alloc()`, `mlx5dr_send_ring_free()`, `mlx5dr_send_info_pool_create()`, and `mlx5dr_send_info_pool_destroy()`.
- Public posting APIs are `mlx5dr_send_postsend_ste()`, `mlx5dr_send_postsend_htbl()`, `mlx5dr_send_postsend_formatted_htbl()`, `mlx5dr_send_postsend_action()`, `mlx5dr_send_postsend_pattern()`, and `mlx5dr_send_postsend_args()`.
- `mlx5dr_send_fill_and_append_ste_send_info()` prepares queued STE update descriptors.
- `struct mlx5dr_send_ring` contains the CQ, RC QP, spinlock, pending WQE accounting, signal threshold, staging buffer, sync buffer, MRs, and error state.
- Local structures model data segments, post-send requests, QP init/RTR/RTS attributes, CQ state, and pooled `mlx5dr_ste_send_info` objects.

## Control Flow
Initialization creates a CQ, creates an internal RC QP, transitions the QP through RST-to-INIT, INIT-to-RTR, and RTR-to-RTS, allocates a staging buffer for non-inline writes, and registers both staging and sync buffers as physical-address MRs. Force-loopback capability controls whether GID lookup is required and whether isolated VL/TC is requested.

Posting first checks device and send-ring error state, locks the ring, drains completions when the pending WQE threshold requires it, fills data segments, and posts WQEs. ICM writes are followed by RDMA reads into the sync MR to enforce ordering; argument updates use `MLX5_OPCODE_FLOW_TBL_ACCESS`. Signaled WQEs are inserted at a threshold cadence, and CQ polling decrements pending work or marks the ring errored on poll failures.

Hash-table posts split large chunks into iterations no larger than the send ring's max post size. Empty entries are filled with a formatted default STE, while used entries copy reduced STE data plus the builder bit mask and then run format-specific `prepare_for_postsend()` if needed.

## Dependencies
The file depends on mlx5 core command layouts, work queue helpers, CQ helpers, QP state transition commands, UAR doorbells, DMA mapping, mkeys, RoCE/GID query support, ICM chunk address/rkey helpers, STE preparation hooks, Linux spinlocks, and device internal-error state.

## Integration Points
`dr_matcher.c` posts formatted start/end anchor tables. `dr_rule.c` queues and posts individual STE updates during insertion, rehash, and deletion. `dr_ste.c` uses this path to initialize next hash tables and free STEs. `dr_ptrn.c` and action code program modify-header patterns, rewrite actions, and runtime argument objects. Domain setup and teardown own send ring and send-info pool lifetimes.

## Risks
Send ordering is critical: write-plus-read synchronization for ICM updates and the signaled completion threshold must keep software from overrunning hardware. The CQ poll error path suppresses later posts by setting `err_state`; higher layers must tolerate skipped posts during device shutdown. Large hash-table iteration math must keep byte sizes, STE counts, and remote addresses aligned. DMA mapping and mkey lifetime must outlive all posted WQEs. The send-info pool is list-based and assumes callers free descriptors exactly once after queued updates are handled.

## Test/Build Signals
Build coverage should include mlx5 CQ/QP/mkey command support and DMA APIs. Runtime tests should allocate/free the ring, post single STE updates, formatted tables, large hash tables, modify-header actions, patterns, and multi-cache-line arguments; exercise inline and staged-buffer paths; force CQ draining, CQ errors, and device internal-error state; and verify no send-info pool leaks after rule create/destroy and rehash sequences.
