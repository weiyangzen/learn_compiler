# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/wq.h

## Purpose
`wq.h` declares mlx5 work queue data structures and provides fast inline operations for queue index translation, occupancy tracking, WQE/CQE lookup, doorbell updates, and CQE ownership checks.

## Important APIs And Data Structures
- `struct mlx5_wq_param` describes creation inputs such as buffer attributes and doorbell-page pointer.
- `struct mlx5_wq_ctrl` owns the backing mlx5 buffer, DMA address, doorbell record, and memory key.
- `struct mlx5_wq_cyc`, `struct mlx5_wq_qp`, `struct mlx5_cqwq`, and `struct mlx5_wq_ll` model cyclic, QP split, completion, and linked-list queues.
- Inline APIs include `mlx5_wq_cyc_is_full()`, `mlx5_wq_cyc_push()`, `mlx5_wq_cyc_pop()`, `mlx5_wq_cyc_get_wqe()`, `mlx5_cqwq_get_cqe()`, `mlx5_cqwq_get_cqe_enhanced_comp()`, `mlx5_wq_ll_push()`, `mlx5_wq_ll_pop()`, and doorbell update helpers.

## Control Flow
Consumers call create functions from `wq.c`, then operate queues through inline counter and index helpers. Cyclic queues advance producer and consumer counters independently, mask counters into WQE indexes, and update hardware-visible doorbell records in big-endian form. Completion queues read CQEs by consumer index, check owner bits against wrap count, and pop entries by incrementing the consumer counter.

Linked-list queues expose a head/tail model where WQEs carry next indexes. Push advances the head to a supplied next entry, pop returns an index to the tail, and reset rebuilds the list in `wq.c`.

## Dependencies
- mlx5 public CQ/QP structures from `linux/mlx5/cq.h`, `linux/mlx5/qp.h`, and `linux/mlx5/mlx5_ifc.h`.
- Endian helpers such as `cpu_to_be32()` and CQE owner/opcode definitions.
- Creation/destruction implementations in `wq.c`.

## Integration Points
- Hot paths in mlx5 TX/RX/CQ code use these inline helpers to avoid function-call overhead.
- CQ polling paths rely on owner-bit checks and wrap-count handling provided here.
- Doorbell records written here are consumed by hardware and by object setup code throughout mlx5.

## Risks
- Counter wrap comparisons, especially `mlx5_wq_cyc_cc_bigger()`, must preserve unsigned wrap semantics.
- CQE owner checks are subtle; incorrect wrap handling can produce false completions or miss valid CQEs.
- Inline doorbell updates assume callers have already ordered WQE/CQE memory writes with the necessary barriers.
- Any field layout change in `wq.c` must remain consistent with these pointer/index helpers.

## Test/Build Signals
- Build failures will surface quickly across mlx5 modules because this header is widely included.
- Runtime validation comes from queue wrap stress, CQ polling correctness, TX/RX completion progress, and debug dumps.
- Tests should include cyclic full/empty transitions, CQ owner wrap, linked-list push/pop, and enhanced-completion CQE handling.
