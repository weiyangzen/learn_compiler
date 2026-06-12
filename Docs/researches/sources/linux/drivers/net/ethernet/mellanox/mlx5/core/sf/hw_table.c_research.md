# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/hw_table.c

## Purpose
This file manages the hardware SF ID table. It allocates local and external-controller SF function IDs, programs firmware SF allocation and software IDs, exposes devlink resource limits, defers recycling when firmware still reports the SF in use, and reclaims missed deletions at destroy time.

## Important APIs/Data Structures
Public APIs are `mlx5_sf_sw_to_hw_id()`, `mlx5_sf_hw_table_sf_alloc()`, `mlx5_sf_hw_table_sf_free()`, `mlx5_sf_hw_table_sf_deferred_free()`, `mlx5_sf_hw_table_init()`, `mlx5_sf_hw_table_cleanup()`, `mlx5_sf_hw_notifier_init()`, `mlx5_sf_hw_notifier_cleanup()`, `mlx5_sf_hw_table_destroy()`, and `mlx5_sf_hw_table_supported()`. `struct mlx5_sf_hw` tracks user SF number, allocated state, and pending-delete state. `struct mlx5_sf_hwc_table` models one controller namespace with array, max count, and starting function ID. `struct mlx5_sf_hw_table` owns local/external controller tables and a lock.

## Control Flow
Initialization queries local and external SF limits/base IDs, registers devlink resources, allocates controller arrays, and stores the table in `dev->priv`. Allocation finds a free slot while rejecting duplicate user SF numbers, sends `ALLOC_SF`, writes the VHCA software ID, optionally arms external-controller events, traces, and returns the software index. Free deallocates firmware SF and clears the slot immediately. Deferred free queries VHCA state; if already allocated it deallocates now, otherwise marks pending delete. The VHCA notifier watches for allocated-state events and recycles pending-delete slots. Destroy deallocates any still-allocated SFs whose firmware events were missed.

## Dependencies
The file depends on SF command wrappers, VHCA query/modify/arm helpers, eswitch SF capacity queries, devlink resource APIs, tracepoints, mutexes, and mlx5 capability helpers.

## Integration Points
`sf/devlink.c` uses this table to reserve IDs for devlink-created SF ports and defer deletion when SFs are active. `sf/vhca_event.c` supplies allocated-state notifications used to complete deferred frees. Devlink reports `max_local_SFs` and `max_external_SFs` resources registered here.

## Risks
The same user SF number must not be allocated twice within a controller table. Deferred free requires a later allocated-state event; missed events are handled only by destroy-time sweep. Local and external controller ranges must not overlap incorrectly, or function ID translation will corrupt lookup and deallocation.

## Test/Build Signals
Runtime tests should cover duplicate `sfnum`, local and external controller allocation, allocation failure unwind after `ALLOC_SF` or `modify_vhca_sw_id`, deferred free for active SFs, notifier-driven recycle, devlink resource registration, and destroy cleanup with pending deletes.
