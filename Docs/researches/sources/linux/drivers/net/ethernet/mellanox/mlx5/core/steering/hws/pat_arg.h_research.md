# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pat_arg.h

## Purpose
`pat_arg.h` declares modify-header pattern cache and argument helper types for the HWS subsystem. It defines chunk-size limits, action/argument data sizes, cache item layout, and the public internal helpers implemented by `pat_arg.c`.

## Important APIs/Data Structures
- `enum mlx5hws_arg_chunk_size` describes supported argument chunk log sizes and the max sentinel.
- `MLX5HWS_MODIFY_ACTION_SIZE` is 8 bytes and `MLX5HWS_ARG_DATA_SIZE` is 64 bytes.
- `struct mlx5hws_pattern_cache` contains the mutex and list of cached patterns.
- `struct mlx5hws_pattern_cache_item` stores firmware pattern ID, copied pattern data, action count, refcount, and list node.
- Prototypes cover size conversion, cache init/uninit, action verification, argument create/destroy/write, pattern get/put, reparse detection, and NOP calculation.

## Control Flow
The header is declarative. It implies callers initialize a pattern cache on context setup, get pattern IDs for modify-header actions, create argument objects sized to action data, write data through send queues, and put patterns/destroy args during action teardown.

## Dependencies
It references `struct mlx5hws_context`, `struct mlx5hws_send_engine`, big-endian modify action words, mutexes, and Linux list heads supplied through the HWS internal include graph.

## Integration Points
Action and context code use this header to manage modify-header firmware state. `pat_arg.c` implements the functions, while HWS action creation and rule application rely on the resulting pattern IDs, argument IDs, data offsets, and WQE write helpers.

## Risks
Chunk enum values are used as log sizes through `BIT()`, so changing the enum order changes allocation behavior. Cache item refcounts are protected by the cache lock and must not be manipulated without it. The fixed 64-byte WQE data granularity must stay synchronized with send WQE layout.

## Test/Build Signals
Build coverage should verify all prototypes match `pat_arg.c`. Runtime coverage should initialize/uninitialize caches, allocate all supported chunk sizes, write arguments, reuse patterns, and reject invalid action patterns.
