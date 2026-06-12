# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_kvdl.c

## Purpose
This file provides the common KVDL allocation facade for Spectrum. KVDL is a shared hardware key-value/data-location resource used by several features for adjacency entries, tunnel multicast records, multicast router eRIF lists, and address pointers. This wrapper serializes access and delegates allocation policy to ASIC-specific `mlxsw_sp_kvdl_ops`.

## Important APIs/Data Structures
- Public APIs: `mlxsw_sp_kvdl_init()`, `mlxsw_sp_kvdl_fini()`, `mlxsw_sp_kvdl_alloc()`, `mlxsw_sp_kvdl_free()`, and `mlxsw_sp_kvdl_alloc_count_query()`.
- `struct mlxsw_sp_kvdl` stores the selected ops table, a mutex protecting allocations, and ops-private storage in a flexible trailing array.
- The APIs key allocations by `enum mlxsw_sp_kvdl_entry_type` and an entry count, returning a hardware entry index.

## Control Flow
Initialization allocates `struct mlxsw_sp_kvdl` plus private bytes from `kvdl_ops->priv_size`, initializes the lock, stores the ops pointer, assigns `mlxsw_sp->kvdl`, and calls `kvdl_ops->init()`. Finalization calls `kvdl_ops->fini()`, destroys the mutex, and frees the object.

Allocation and free both lock `kvdl_lock`, call the corresponding backend op, and unlock. Allocation size query is read-only and delegates directly to the backend without taking the wrapper lock.

## Dependencies
This file depends on `spectrum.h` for `struct mlxsw_sp`, KVDL ops, and entry type definitions. Actual allocation algorithms and hardware resource layout are intentionally outside this file.

## Integration Points
- NVE multicast records allocate `MLXSW_SP_KVDL_ENTRY_TYPE_TNUMT`.
- NVE tunnel initialization allocates adjacency KVDL entries.
- Multicast routing TCAM eRIF sublists allocate `MLXSW_SP_KVDL_ENTRY_TYPE_MCRIGR`.
- IPIP GRE6 and NVE IPv6 address paths indirectly depend on address-to-KVDL helpers built on shared KVDL storage.

## Risks
- The wrapper assumes all stateful alloc/free operations must be serialized; backend code should not bypass this path unless it provides equivalent locking.
- Failure in backend init must leave no published usable KVDL state beyond the briefly assigned `mlxsw_sp->kvdl`.
- `alloc_count_query()` does not lock, so backend implementations must make this safe or only expose static sizing.

## Test/Build Signals
- Build should validate backend ops signatures and flexible storage sizing.
- Resource stress tests should allocate/free multiple entry types concurrently and verify no leaks at `mlxsw_sp_kvdl_fini()`.
- Error injection in backend init/allocation should verify cleanup and lock release.
