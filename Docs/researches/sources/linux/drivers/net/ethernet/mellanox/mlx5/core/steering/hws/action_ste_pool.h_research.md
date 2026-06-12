# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action_ste_pool.h

## Purpose
`action_ste_pool.h` declares the action STE table allocator interface and its pool, table, element, and chunk data structures. It is the public contract used by context setup, rule/action code, and debug dumping to share action STE resources.

## Important APIs and Data Structures
- Size constants define initial table size, growth step, maximum table size, cleanup cadence, and expiration interval.
- `struct mlx5hws_action_ste_table` wraps an STE pool, jump STC chunk, RX/TX RTC IDs, list node, parent element, and `last_used` timestamp.
- `struct mlx5hws_action_ste_pool_element` groups tables by pool optimization mode: unoptimized RX/TX, RX-only original, or TX-only mirror. It also tracks the largest allocated log size.
- `struct mlx5hws_action_ste_pool` owns the per-queue mutex and one element per optimization mode.
- `struct mlx5hws_action_ste_chunk` is the rule-facing handle containing the table pointer and allocated STE pool chunk.
- Public APIs initialize/uninitialize context pools and allocate/free chunks.

## Control Flow
Callers initialize all context action STE pools once during context setup, then allocate chunks by setting `chunk->ste.order` before calling `mlx5hws_action_ste_chunk_alloc()`. Successful allocation fills in the backing table and STE offset. Freeing returns the chunk through `mlx5hws_action_ste_chunk_free()`.

## Dependencies
The header depends on context, pool, list, mutex, and delayed-work types supplied by the HWS internal include stack. The constants are consumed by the C implementation for table growth and delayed cleanup.

## Integration Points
Context owns an array of these pools, one per queue. BWC and normal rule paths can use chunks to stage action STEs. Debug code needs the table and pool fields to expose action STE table RTC/STE identifiers.

## Risks
- Callers must set `chunk->ste.order` before allocation; the API does not encode that in the type system.
- The comment says allocation populates `chunk->tbl`, but the actual field is `chunk->action_tbl`; this documentation mismatch can confuse future users.
- The pool lock is intentionally coarse and assumes low contention; highly concurrent action STE churn could expose latency.

## Test/Build Signals
Header build coverage checks structure visibility and declarations. Functional signals include successful context open/close, action STE chunk allocation/free under all skip flag combinations except both-skip, and delayed cleanup not racing with active chunk allocation.
