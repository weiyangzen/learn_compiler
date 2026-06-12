# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/vport.c

## Purpose
`vport.c` provides HWS vport GVMI discovery and caching. It initializes vport lookup state for eswitch-manager contexts, handles manager/uplink special cases, and dynamically queries/cache GVMI values for other vports.

## Important APIs and Data Structures
- Public APIs are `mlx5hws_vport_init_vports()`, `mlx5hws_vport_uninit_vports()`, and `mlx5hws_vport_get_gvmi()`.
- The implementation uses `ctx->vports.vport_gvmi_xa` as an xarray from vport number to GVMI value.
- `ctx->vports.esw_manager_gvmi` and `ctx->vports.uplink_gvmi` store always-known values.
- `hws_vport_add_gvmi()` performs dynamic query and xarray insertion.

## Control Flow
Initialization is a no-op unless the context is an eswitch manager. For managers it initializes the xarray, queries the local GVMI for the eswitch manager, and sets uplink GVMI to zero. Lookup rejects non-eswitch-manager contexts, returns cached manager/uplink values for special vports, otherwise repeatedly loads from the xarray and queries/inserts on a miss. If another thread inserts first, `-EBUSY` is tolerated by reloading.

## Dependencies
- Includes `internal.h` for HWS context, capability, command, and logging definitions.
- Uses `mlx5hws_cmd_query_gvmi()` to query local or other-vport VHCA IDs.
- Uses Linux xarray APIs `xa_init()`, `xa_insert()`, `xa_load()`, `xa_destroy()`, and value encoding helpers.
- Depends on `MLX5_VPORT_ECPF`, `MLX5_VPORT_PF`, and `MLX5_VPORT_UPLINK`.

## Integration Points
- HWS actions and table programming that target vports use GVMI to fill ownership or hit metadata.
- Context initialization and teardown call the init/uninit functions.
- The dynamic lookup pattern mirrors SWS domain vport-cap caching in `dr_domain.c`.

## Risks
- The `load_entry` loop relies on `hws_vport_add_gvmi()` returning `-EBUSY` only when another insertion has made progress.
- Uplink GVMI is hard-coded to zero; changes in firmware representation would require updates here.
- Non-manager contexts cannot resolve GVMI and receive `-EINVAL`, so callers must be domain-aware.

## Test and Build Signals
- Build should catch xarray value-cast and command prototype changes.
- Runtime tests should query manager, uplink, and dynamically discovered VF/SF vports.
- Race tests should exercise concurrent first lookup of the same vport and verify `-EBUSY` reload handling.
