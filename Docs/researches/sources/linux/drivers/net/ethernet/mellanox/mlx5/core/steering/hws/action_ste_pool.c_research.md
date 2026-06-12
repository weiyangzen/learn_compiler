# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/action_ste_pool.c

## Purpose
`action_ste_pool.c` implements the per-queue repository of action STE tables used by HWS rules. It allocates STE pools, creates paired RX/TX RTCs and a jump STC for each action STE table, hands out STE chunks to rules, and periodically garbage-collects stale full tables.

## Important APIs and Data Structures
- `hws_action_ste_table_alloc()` creates a new `mlx5hws_action_ste_table`, growing log size from the parent element's previous largest table up to `MLX5HWS_ACTION_STE_TABLE_MAX_LOG_SZ`.
- `hws_action_ste_table_create_pool()` creates an STE pool with buddy allocation, FDB table type, and the requested pool optimization mode.
- `hws_action_ste_table_create_single_rtc()` creates RX or TX RTC objects over the STE/STC base IDs and applies zero log size on the skipped side for optimized RX-only or TX-only pools.
- `hws_action_ste_table_create_stc()` creates a single STC action that jumps from match STEs to the action STE table.
- `mlx5hws_action_ste_pool_init()` and `mlx5hws_action_ste_pool_uninit()` allocate one pool per context queue and manage delayed cleanup work.
- `mlx5hws_action_ste_chunk_alloc()` and `mlx5hws_action_ste_chunk_free()` are the external allocation/free API for rule-owned action STE chunks.

## Control Flow
Initialization allocates an array sized by `ctx->queues`, initializes each pool's mutex and three optimization elements, stores it in `ctx->action_ste_pool`, and schedules delayed cleanup. Each element has `available` and `full` lists.

Chunk allocation rejects the invalid `skip_rx && skip_tx` case, locks the per-pool mutex, picks an element based on skip flags, scans available tables for a successful buddy allocation, and creates a larger table if none has space. If the selected table becomes empty according to pool accounting, it is moved to the `full` list. Chunk free returns the chunk to the table pool, updates `last_used`, and moves the table to `available`.

Cleanup walks all per-queue pools under their locks, moves stale full tables from available lists to a temporary cleanup list, unlocks, destroys those tables, and reschedules itself.

## Dependencies
The file depends on pool creation/allocation APIs, command RTC destroy/create, context capability and reparse helpers, action STC allocation/free, delayed work, jiffies time helpers, and kernel lists/mutexes. It uses FDB RX/TX firmware table types and trivial match definers from context capabilities.

## Integration Points
The context lifecycle calls pool init/uninit. Rule creation code can allocate action STE chunks from the pool associated with its send queue. Debug dumping iterates action STE pool lists and reports table RTC/STE IDs. Command programming is used to create RTCs and the jump STC for each action table.

## Risks
- Cleanup and allocation share list state, so lock coverage around `available` and `full` movement is critical.
- The table-full/empty naming relies on `mlx5hws_pool_empty()` and `mlx5hws_pool_full()` semantics; wrong interpretation could move tables to the wrong list or leak capacity.
- Error unwinding during table allocation must destroy STC, RTCs, pool, and heap object in reverse order.
- Zero-sized RX/TX RTC sides for optimized pools must match skip flags, or bidirectional rules could get inconsistent action STE indices.

## Test/Build Signals
Useful signals include module build success, repeated rule create/delete over RX-only, TX-only, and RX/TX flows, action STE table growth, cleanup after `MLX5HWS_ACTION_STE_POOL_EXPIRE_SECONDS`, and debug output listing action STE tables with valid RTC and STE base IDs.
