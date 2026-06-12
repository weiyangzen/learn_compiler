# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/send.c

## Purpose
`send.c` implements the hardware steering (HWS) send engine for mlx5 rule operations. It owns the cyclic SQ/CQ pair used to post GTA table-access WQEs, process completions, retry collision insertions, drain queues, and fall back to firmware-generated WQEs when direct queue posting is not usable.

## Important APIs and Data Structures
- Public queue lifecycle APIs include `mlx5hws_send_queues_open()`, `mlx5hws_send_queues_close()`, `mlx5hws_send_queue_action()`, and `mlx5hws_send_queue_poll()`.
- WQE posting is driven by `mlx5hws_send_engine_post_start()`, `mlx5hws_send_engine_post_req_wqe()`, `mlx5hws_send_engine_post_end()`, and the higher-level `mlx5hws_send_ste()`.
- Dependent rule WQEs are buffered with `mlx5hws_send_add_new_dep_wqe()`, `mlx5hws_send_abort_new_dep_wqe()`, and flushed by `mlx5hws_send_all_dep_wqe()`.
- The file operates on `struct mlx5hws_send_engine`, `struct mlx5hws_send_ring`, `struct mlx5hws_send_ring_sq`, `struct mlx5hws_send_ring_cq`, and `struct mlx5hws_send_ring_priv` from `send.h`.
- Completion state is split between hardware CQ entries and the software `completed` ring used by `mlx5hws_send_engine_gen_comp()`.

## Control Flow
Queue open allocates completion entries, creates a CQ, allocates SQ buffers and private metadata, creates the SQ, and transitions it to RDY. Posting starts by reserving one or more WQEBBs, writing GTA control/data segments, filling the mlx5 WQE control segment, recording rule/user metadata in `wr_priv`, advancing `cur_post`, and optionally ringing the doorbell. `mlx5hws_send_ste()` emits RTC1 and/or RTC0 WQEs and adjusts fence/notify semantics so completion is reported on the intended last WQE. Polling first drains generated software completions, then consumes CQEs, synthesizes success completions for unsignaled WQEs before the signaled counter, updates per-rule pending counts/status, and records user results.

## Dependencies
- Includes `internal.h` for HWS context, rule, command, matcher, and logging definitions.
- Includes `lib/clock.h` for mlx5 timing/support utilities used by the send path.
- Uses core mlx5 work queue, CQ, SQ, UAR, PD, command, DMA barrier, and CQE helper APIs.
- Calls rule helpers such as `mlx5hws_rule_move_hws_remove()`, `mlx5hws_rule_free_action_ste()`, and `mlx5hws_rule_clear_resize_info()`.
- Uses capability helpers including native/BWC support checks and BWC queue-id helpers.

## Integration Points
- Rule create/update/delete paths prepare `mlx5hws_send_ste_attr` and rely on this file to commit STE activation/deactivation to RTCs.
- Table/matcher resize flows depend on `hws_send_engine_update_rule_resize()` to reconcile move state and cleanup after completions.
- Control path queue draining uses `MLX5HWS_SEND_QUEUE_ACTION_DRAIN_SYNC` and `MLX5HWS_SEND_QUEUE_ACTION_DRAIN_ASYNC`.
- Firmware command fallback `mlx5hws_send_stes_fw()` integrates with `mlx5hws_cmd_generate_wqe()` and still feeds the same software completion list.

## Risks
- SQ ring accounting assumes queue sizes are powers of two after rounding and that `MAX_WQES_PER_RULE` bounds per-rule WQEBB use.
- Doorbell and DMA ordering depends on `dma_wmb()`, `wmb()`, and doorbell record updates; weakening these barriers can expose stale WQEs to hardware.
- Error CQE handling prints only the first error per engine, so later independent failures may be hidden after an avalanche starts.
- Retry logic rewrites failed WQEs to collision RTCs when `retry_id` exists; incorrect `used_id` or retry-id wiring can leave rule RTC state inconsistent.
- Drain operations assume the last posted WQE can be signaled; calling drain on an uninitialized or empty ring would need surrounding invariants.

## Test and Build Signals
- Kernel build coverage should compile this file with HWS enabled and validate mlx5 work queue/CQ structure offsets.
- Runtime smoke tests should open/close queues, post rules targeting RTC0, RTC1, and both, then poll for ordered completions.
- Failure-path tests should cover bad CQEs, retry RTC insertion, queue drain sync, firmware fallback, and resize move cleanup.
- Lockdep coverage is useful for BWC send queue lock-class initialization and queue mutex use.
