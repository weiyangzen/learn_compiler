# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum1_kvdl.c

## Purpose

`spectrum1_kvdl.c` implements the Spectrum-1 KVD linear allocator. It partitions a fixed linear KVD space into singles, chunks, and large chunks, provides allocation/free/query callbacks for generic KVDL users, and registers devlink resources and occupancy callbacks for the partitioned linear area.

## Important APIs/Data Structures

- Fixed partition constants define base, size, end, and allocation granularity for singles (`1` entry), chunks (`32` entries), and large chunks (`512` entries).
- `struct mlxsw_sp1_kvdl_part_info` describes each partition's index range, allocation size, and devlink resource ID.
- `struct mlxsw_sp1_kvdl_part` stores partition info and a flexible `usage[]` bitmap where each bit represents one allocation unit.
- `struct mlxsw_sp1_kvdl` stores the three partition pointers.
- `mlxsw_sp1_kvdl_ops` exports init/fini/alloc/free/allocation-size-query callbacks.
- `mlxsw_sp1_kvdl_resources_register()` registers child devlink resources for linear singles, chunks, and large chunks.

## Control Flow

Initialization creates each partition, optionally reading user-configured devlink resource sizes and adjusting contiguous ranges. It registers occupancy callbacks for total linear use and per-partition use. Allocation picks the smallest partition whose allocation size can satisfy the requested entry count, finds the first zero usage bit, sets it, and returns the computed KVDL index. Free maps the KVDL index back to its partition and clears the usage bit. Fini unregisters occupancy callbacks and frees partition memory. Resource registration computes maximum linear size from KVD total minus required hash minima and registers each child partition with its own granularity.

## Dependencies

The file depends on `linux/kernel.h`, `linux/bitops.h`, and `spectrum.h`. It uses bitmap helpers, devlink resource APIs, mlxsw core resource wrappers, `priv_to_devlink()`, and allocation helpers such as `kzalloc_flex()`.

## Integration Points

`spectrum.c` selects `mlxsw_sp1_kvdl_ops` for Spectrum-1 and calls `mlxsw_sp1_kvdl_resources_register()` from Spectrum-1 KVD resource registration. Generic KVDL users request entries through the ops table for adjacency, action sets, PBS, multicast replication, IPv6 address storage, and related entry types, though this backend only uses request size rather than type-specific partitions.

## Risks

- The allocator rounds every request up to one of three fixed sizes, so fragmentation and internal waste are expected, especially for requests just over a partition boundary.
- Resource-size updates must keep partitions contiguous. Incorrect devlink sizes can shift later partition ranges and affect index-to-partition mapping.
- `mlxsw_sp1_kvdl_free()` silently returns if the index does not map to a known partition, which can hide caller bugs.
- There is no explicit lock in this file; callers must serialize KVDL allocation/free if concurrent access is possible.
- Resource registration uses static size params and multiple child resources. Failed registration relies on higher-level cleanup in `spectrum.c`.

## Test/Build Signals

Build signals include successful use of devlink resource APIs and flexible bitmap allocation. Runtime signals include devlink reporting the KVD linear child resources, occupancy increasing/decreasing as KVDL users allocate/free entries, successful boot with default and user-sized KVD partitions, and no `-ENOBUFS` under expected ACL/router/NVE workloads.
