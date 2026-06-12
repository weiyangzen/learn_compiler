# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_dpipe.h

## Purpose
This header declares the Spectrum DPIPE lifecycle API and the devlink DPIPE table names used by the implementation and any registration consumers.

## Important APIs and Data Structures
The header exposes `mlxsw_sp_dpipe_init(struct mlxsw_sp *mlxsw_sp)` and `mlxsw_sp_dpipe_fini(struct mlxsw_sp *mlxsw_sp)`. It defines four table-name constants: `MLXSW_SP_DPIPE_TABLE_NAME_ERIF`, `MLXSW_SP_DPIPE_TABLE_NAME_HOST4`, `MLXSW_SP_DPIPE_TABLE_NAME_HOST6`, and `MLXSW_SP_DPIPE_TABLE_NAME_ADJ`.

No structures are defined here; the implementation keeps all DPIPE table ops and metadata local to `spectrum_dpipe.c`.

## Control Flow
Spectrum device initialization calls the init function after core devlink and router-related state are available. Device teardown calls fini to unregister all DPIPE tables and headers. The table-name macros are used consistently for register/unregister and resource association.

## Dependencies
The header assumes `struct mlxsw_sp` is visible to consumers through prior includes or indirect declarations. It is guarded by `_MLXSW_PIPELINE_H_`.

## Integration Points
`spectrum_dpipe.c` includes this header for the public API and table names. Other Spectrum init code can include it to hook DPIPE registration into device lifecycle without depending on implementation-local table definitions.

## Risks
Changing table-name macros changes devlink user-visible table names and must stay synchronized with unregister/resource-set calls. The guard name uses "PIPELINE" rather than "DPIPE"; that is harmless but can be confusing if another pipeline header is introduced.

## Test and Build Signals
Compile coverage should confirm all init/fini users include this header cleanly. Runtime validation is devlink showing tables with these exact names and teardown unregistering them without stale devlink entries.
