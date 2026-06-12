# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pool.h

## Purpose
`pool.h` declares the private HWS pool abstraction for firmware STE/STC resource ranges. It defines allocation attributes, resource handles, database mode, function pointers, public pool operations, and helpers to retrieve base IDs and fullness state.

## Important APIs/Data Structures
- `enum mlx5hws_pool_type` distinguishes STE and STC resources.
- `struct mlx5hws_pool_chunk` identifies an allocation by offset and order.
- `struct mlx5hws_pool_resource` records the owning pool, firmware base ID, and range.
- `enum mlx5hws_pool_flags` selects buddy allocator support.
- `enum mlx5hws_pool_optimize` controls whether original or mirror FDB resource allocation can be optimized to size zero.
- `struct mlx5hws_pool_attr` configures pool type, table type, flags, optimization, and allocation log size.
- `struct mlx5hws_pool` holds context, resources, database union, mutex, accounting, and database operation callbacks.

## Control Flow
The header contains inline base-ID accessors and mutex-protected `mlx5hws_pool_empty()` / `mlx5hws_pool_full()` checks. Full lifecycle and allocation logic is implemented in `pool.c`.

## Dependencies
It references `struct mlx5hws_context`, `struct mlx5hws_buddy_mem`, HWS table type, mutexes, and kernel bit macros. Consumers need `pool.c` and command/table helpers for actual firmware resource management.

## Integration Points
Context and action/table code use this abstraction to reserve STC and STE resources. Matchers use STC pool base IDs for RTC creation and action STE code uses chunk allocation for per-rule action STE tables.

## Risks
The available element count is protected by the pool mutex; direct field access outside helpers can race. Base ID helpers assume resources have been allocated and are non-NULL. Optimization flags affect mirror/original resource sizes and must match table direction assumptions.

## Test/Build Signals
Build should validate all HWS users see the pool definitions. Runtime signals include correct empty/full reporting, valid base IDs for primary and mirror resources, and successful chunk allocation under both bitmap and buddy modes.
