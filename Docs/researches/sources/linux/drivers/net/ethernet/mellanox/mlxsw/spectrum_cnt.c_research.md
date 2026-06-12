# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_cnt.c

## Purpose
This file manages allocation of hardware counter indexes for Spectrum features. It divides the hardware counter pool into devlink-visible sub-pools, tracks bitmap usage, exposes occupancy to devlink resources, and provides allocation/free APIs for flow and RIF counters.

## Important APIs and Data Structures
`struct mlxsw_sp_counter_pool` is the runtime allocator: it stores total pool size, a usage bitmap, a spinlock for allocation, aggregate active entry count, and a flexible array of sub-pools. `struct mlxsw_sp_counter_sub_pool` describes each sub-pool's size, base index, hardware entry size resource, devlink resource metadata, bank count, and active entry counter.

`mlxsw_sp_counter_sub_pools[]` declares two sub-pools: flow counters use packet/byte counter entry size and six banks, while RIF counters use router-basic counter entry size and two banks. The public APIs are `mlxsw_sp_counter_pool_init()`, `mlxsw_sp_counter_pool_fini()`, `mlxsw_sp_counter_alloc()`, `mlxsw_sp_counter_free()`, and `mlxsw_sp_counter_resources_register()`.

## Control Flow
`mlxsw_sp_counter_resources_register()` registers the top-level counter resource using `COUNTER_POOL_SIZE` and `COUNTER_BANK_SIZE`, then registers sub-resources sized by their configured bank counts. It also checks that the static bank split does not exceed available banks.

`mlxsw_sp_counter_pool_init()` allocates the flexible pool object, copies the static sub-pool descriptors, initializes the spinlock and active count, reads the top-level devlink resource size, registers occupancy callbacks, allocates the bitmap, and initializes sub-pools. Sub-pool init validates the entry-size resources, reads each sub-resource size from devlink, registers per-sub-pool occupancy callbacks, and assigns monotonically increasing base indexes.

`mlxsw_sp_counter_alloc()` locks the bitmap, searches for the next zero bit inside the requested sub-pool range, verifies that the sub-pool entry size fits before the stop index, marks all bits belonging to that hardware entry, unlocks, returns the base counter index, and increments both sub-pool and pool active counts. `mlxsw_sp_counter_free()` validates the counter index, clears the entry-size range, and decrements the same counts.

## Dependencies
The file depends on `spectrum_cnt.h` for the public enum and prototypes. It uses `mlxsw_core_res_valid/get()` and `MLXSW_CORE_RES_*` resource IDs, devlink resource registration and occupancy callbacks, Linux bitmaps, spinlocks, atomics, and allocation helpers.

## Integration Points
RIF and flow offload code use this allocator through the header APIs to obtain hardware counter indexes. Devlink resource reporting consumes the registered occupancy callbacks for both aggregate counters and sub-pools. Spectrum device initialization must register resources before pool init so devlink resource sizes are available.

## Risks
Sub-pool sizing is bank-count based and can produce a final sub-pool that is not an integer number of counter entries; allocation explicitly checks overflow, but callers must free with the same sub-pool ID used for allocation. `mlxsw_sp_counter_free()` only checks `counter_index >= pool_size`; it assumes the caller supplies a valid aligned index and sub-pool. Incorrect devlink resource sizing or missing hardware entry-size resources returns `-EIO` or can strand capacity.

## Test and Build Signals
Build should catch enum/prototype mismatches with `spectrum_cnt.h`. Runtime checks include devlink resource tree showing counter and sub-counter resources with changing occupancy, allocation returning `-ENOBUFS` when exhausted, and pool fini producing no warnings about non-empty bitmap or active counts.
