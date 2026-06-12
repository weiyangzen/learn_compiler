# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pool.c

## Purpose
`pool.c` implements a generic HWS resource pool for STE and STC firmware objects. It allocates a firmware resource range, tracks suballocations with either a bitmap or buddy allocator, supports FDB mirror resources, and exposes chunk allocate/free operations.

## Important APIs/Data Structures
- `hws_pool_create_one_resource()` creates an STE or STC firmware object range and wraps it in `struct mlx5hws_pool_resource`.
- `hws_pool_resource_alloc()` creates the primary resource and, for FDB tables, a mirror resource with table type selected by `mlx5hws_table_get_res_fw_ft_type()`.
- Bitmap database mode supports only order-0 allocations; buddy database mode supports variable-order chunks.
- Public APIs are `mlx5hws_pool_create()`, `mlx5hws_pool_destroy()`, `mlx5hws_pool_chunk_alloc()`, and `mlx5hws_pool_chunk_free()`.

## Control Flow
Pool creation allocates the pool object, copies attributes, selects bitmap versus buddy mode from flags, initializes available element count, initializes the chosen allocation database, allocates firmware resources, initializes the mutex, and returns the pool. Allocation locks the pool, asks the selected database for a chunk, decrements available elements on success, and unlocks. Free locks, returns the chunk to the selected database, increments available elements, and unlocks. Destroy warns if the pool is not full, destroys firmware resources, uninitializes the database, destroys the mutex, and frees the pool.

## Dependencies
The file depends on `internal.h` for HWS command/table/logging helpers and on `buddy.h` for variable-order allocation. It calls firmware command wrappers for STE/STC create/destroy, Linux bitmap helpers, mutexes, and kernel allocators.

## Integration Points
HWS context code creates STC/STE pools used by matchers and action STE allocation. `matcher.c` uses pool base IDs indirectly for RTC creation. Rule/action STE code consumes chunk allocation/free to reserve action STE memory.

## Risks
Bitmap mode rejects nonzero order allocations. Destroying a non-full pool logs an error but still proceeds, so callers must prevent use-after-free by balancing chunks. FDB mirror allocation must be unwound correctly when mirror creation fails. Available element accounting depends on correct chunk order and no double-free.

## Test/Build Signals
Tests should cover STE and STC pool creation, FDB mirror resource allocation, bitmap order-0 allocation/free/exhaustion, buddy variable-order allocation/free, non-empty destroy diagnostics, and failure unwinds for firmware object creation.
