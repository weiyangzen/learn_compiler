# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_policer.c

## Purpose
This file manages Spectrum global policers used by offloaded actions. It implements single-rate bandwidth policer allocation, parameter validation, QPCR hardware programming, drop counter reads, devlink resource reporting, and generation-specific burst-size limits.

## Important APIs/Data Structures
- Public APIs: `mlxsw_sp_policer_add()`, `mlxsw_sp_policer_del()`, `mlxsw_sp_policer_drops_counter_get()`, `mlxsw_sp_policers_init()`, `mlxsw_sp_policers_fini()`, `mlxsw_sp_policer_resources_register()`.
- `struct mlxsw_sp_policer_core` stores registered families, core ops, and burst-size limits.
- `struct mlxsw_sp_policer_family` owns a policer IDR range, hardware QPCR family type, lock, occupancy counter, and family ops.
- `struct mlxsw_sp_policer` stores validated params and allocated hardware index.
- `mlxsw_sp1_policer_core_ops` and `mlxsw_sp2_policer_core_ops` select different CBS bit limits.

## Control Flow
Initialization allocates the core, runs generation-specific core init, then registers all policer families. The single-rate family skips CPU policer indexes by setting its usable range from `MAX_CPU_POLICERS` to `MAX_GLOBAL_POLICERS`, initializes occupancy, and registers devlink occupancy reporting.

Adding a policer validates params, allocates a policer object, reserves an IDR index, writes QPCR with rate in Kbps and burst-size exponent, clears the counter, and returns the index. Failure after index allocation frees the index and object. Deletion removes the index from the family IDR, decrements occupancy, and frees the object. Counter reads query QPCR and return violation count.

## Dependencies
The file depends on Linux IDR, mutex, atomics, devlink resource APIs, log2/power-of-two helpers, netlink extack, and mlxsw QPCR register helpers. It consumes hardware resources `MAX_GLOBAL_POLICERS` and `MAX_CPU_POLICERS`.

## Integration Points
- TC flower police actions validate high-level action constraints in `spectrum_flower.c`, then allocate hardware policers through ACL action helpers backed by this manager.
- Devlink resource registration exposes global and single-rate policer capacities and occupancy.
- ASIC generation setup chooses burst-size minimum/maximum via `mlxsw_sp->policer_core_ops`.

## Risks
- Only byte-based single-rate policing is supported; packet-rate, peak-rate, average-rate, and overhead handling are rejected before or during allocation.
- Burst must be a power of two and within generation-specific hardware exponent limits. Flower rounds burst up before using policer actions.
- `mlxsw_sp_policers_init()` iterates from 0 through `MLXSW_SP_POLICER_TYPE_MAX`; family array entries must be populated for all indexes in that range.
- QPCR programming failure after ID allocation must roll back occupancy and IDR state.

## Test/Build Signals
- Tests should cover valid and invalid rates/bursts, CPU policer range skipping, add/delete occupancy, QPCR counter reads, devlink resource registration, and Spectrum-1 vs Spectrum-2 burst limits.
