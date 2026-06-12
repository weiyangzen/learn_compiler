# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pat_arg.c

## Purpose
`pat_arg.c` manages modify-header pattern caching and argument allocation/writing for HWS actions. It converts action counts/data sizes into hardware argument allocation sizes, creates/destroys firmware pattern and argument objects, posts argument write WQEs, and inserts NOPs to separate dependent modify actions.

## Important APIs/Data Structures
- Size helpers map byte sizes or action counts to `enum mlx5hws_arg_chunk_size` and argument element counts.
- `mlx5hws_pattern_cache` stores cached firmware modify-header pattern IDs in an LRU-style list with refcounts.
- `mlx5hws_pat_require_reparse()` detects modify actions that require packet reparse, including insert/remove/unknown actions and writes to ethertype or IPv6 next header.
- `mlx5hws_arg_create()`, `mlx5hws_arg_destroy()`, and `mlx5hws_arg_create_modify_header_arg()` manage firmware argument objects.
- `mlx5hws_arg_write()`, `mlx5hws_arg_decapl3_write()`, and `mlx5hws_arg_write_inline_arg_data()` write argument data through send queues.
- `mlx5hws_pat_verify_actions()` validates action IDs, and `mlx5hws_pat_calc_nop()` inserts NOP actions between dependent modifications.

## Control Flow
Pattern get locks the cache, searches for an equivalent pattern, increments/moves it if found, otherwise creates a firmware header-modify pattern object, adds a cache item, and returns the ID. Pattern put locks the cache, finds by ID, decrements refcount, and destroys both cache item and firmware object when the count reaches zero.

Argument creation computes the single-entry and bulk log sizes, validates against context capabilities, creates a firmware argument object, and optionally writes initial data synchronously through the control queue. Data writes split payloads into 64-byte WQE chunks. NOP calculation walks modify actions, detects read/write or same-destination dependency with the previous action, and inserts a NOP before the dependent action if capacity allows.

## Dependencies
The file depends on `internal.h`, command helpers for header modify pattern and argument firmware objects, send-engine posting/draining, action helper `mlx5hws_action_prepare_decap_l3_data()`, PRM modify action fields, context capabilities, mutex locking, and kernel list/allocation utilities.

## Integration Points
Action creation code uses pattern caching and argument creation when building modify-header actions. Rule action application uses argument offsets/data written by these helpers. `fs_hws_pools.c` and `fs_hws.c` provide per-rule modify-header data and offsets that eventually use these argument mechanisms through action code.

## Risks
Pattern comparison intentionally ignores values for SET/ADD-like actions but compares full COPY/ADD_FIELD actions, so incorrect pattern normalization can cause unsafe sharing. The cache teardown function only destroys the mutex and object; callers must ensure cached patterns were put before uninit. Argument size validation depends on firmware capability bounds. `mlx5hws_arg_write_inline_arg_data()` uses the last send queue under `ctrl_lock`; queue selection assumptions must remain valid. NOP insertion only compares adjacent actions.

## Test/Build Signals
Tests should cover size rounding, unsupported oversized arguments, pattern cache hit/miss/refcount/destroy, reparse detection for structural header changes, WQE writes with full and leftover 64-byte chunks, synchronous inline write failures, action ID verification, and NOP insertion for dependent modify actions.
