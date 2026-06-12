# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/buddy.h

## Purpose
`buddy.h` declares the HWS buddy allocator data structure and its create, cleanup, allocate, and free APIs.

## Important APIs and Data Structures
- `struct mlx5hws_buddy_mem` stores per-order bitmap pointers, per-order free counts, and the maximum order.
- `mlx5hws_buddy_create()` returns an initialized allocator or `NULL`.
- `mlx5hws_buddy_cleanup()` releases allocator internals.
- `mlx5hws_buddy_alloc_mem()` returns a segment offset or a negative error code.
- `mlx5hws_buddy_free_mem()` returns a segment by offset and order.

## Control Flow
The expected lifecycle is create, perform serialized alloc/free operations, cleanup, and then free the outer allocator object by the owner if needed. Allocation and free are order-based and assume power-of-two segment sizes.

## Dependencies
The header depends on Linux integer types and is included by the allocator implementation and pool code through the HWS internal include stack.

## Integration Points
It is a low-level utility for HWS resource pools, including STE/STC allocation paths used by action STE table management and matcher resources.

## Risks
- The API does not expose lock ownership, so callers must know it is not thread-safe.
- Allocation uses an `int` return value, which means segment offsets must fit in signed int range.
- Cleanup does not take a double pointer and does not clear caller state.

## Test/Build Signals
Compile coverage confirms all users agree on the struct layout. Runtime signals should include successful allocation/free sequences through HWS pool users and no leaked bitmap allocations on pool teardown.
