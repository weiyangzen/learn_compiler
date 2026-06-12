# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_cnt.h

## Purpose
This header exposes the Spectrum counter-pool allocator to the rest of the driver. It defines the supported counter sub-pool IDs and declares initialization, cleanup, allocation, free, and devlink resource-registration functions implemented in `spectrum_cnt.c`.

## Important APIs and Data Structures
`enum mlxsw_sp_counter_sub_pool_id` names the two allocation classes: `MLXSW_SP_COUNTER_SUB_POOL_RIF` and `MLXSW_SP_COUNTER_SUB_POOL_FLOW`. The function prototypes are `mlxsw_sp_counter_alloc()`, `mlxsw_sp_counter_free()`, `mlxsw_sp_counter_pool_init()`, `mlxsw_sp_counter_pool_fini()`, and `mlxsw_sp_counter_resources_register()`.

The header does not define allocator internals. It includes `core.h` and `spectrum.h` so callers can pass `struct mlxsw_core *` and `struct mlxsw_sp *` without local forward declarations.

## Control Flow
Callers first register counter resources against `struct mlxsw_core`, then initialize the per-device counter pool on `struct mlxsw_sp`. Feature code allocates a counter index from a specific sub-pool and later frees that index with the same sub-pool ID. Device teardown calls the pool fini function after users have released counters.

## Dependencies
The header depends directly on `core.h` and `spectrum.h`. Its ABI depends on the enum ordering matching the static sub-pool table in `spectrum_cnt.c`; the C file uses designated initializers, but external callers still rely on stable enum names.

## Integration Points
Routing code uses the RIF sub-pool for router-interface counters. ACL/flow offload code uses the flow sub-pool for packet/byte counters. Device initialization and devlink resource setup include the pool init and resource registration declarations from this header.

## Risks
Adding a new enum value requires updating `spectrum_cnt.c`'s static sub-pool descriptor array and devlink resource registration logic. Misusing `mlxsw_sp_counter_free()` with a different sub-pool ID than allocation can corrupt allocator accounting because the implementation clears a range sized by the supplied sub-pool.

## Test and Build Signals
Compiler coverage is the primary signal: all users should include this header rather than open-code prototypes. Runtime validation comes from successful counter allocation in RIF and flow paths and clean teardown without counter-pool warnings.
