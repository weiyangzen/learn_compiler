# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/legacy.h

## Purpose
`legacy.h` declares the mlx5 E-Switch legacy mode lifecycle, per-vport legacy ACL lifecycle, and legacy drop-stat query API.

## Important APIs/Data Structures
- `MLX5_LEGACY_SRIOV_VPORT_EVENTS` defines the vport events enabled in legacy SR-IOV mode.
- `esw_legacy_enable()` and `esw_legacy_disable()` manage legacy mode.
- `esw_legacy_vport_acl_setup()` and `_cleanup()` manage legacy vport ACLs.
- `mlx5_esw_query_vport_drop_stats()` reports vport drop statistics.
- Uses `struct mlx5_eswitch`, `struct mlx5_vport`, `struct mlx5_core_dev`, and `struct mlx5_vport_drop_stats`.

## Control Flow
No executable control flow is present. The declarations are used by E-Switch mode management and statistics paths.

## Dependencies
- Relies on vport event bit definitions and mlx5 core/E-Switch types from includers.
- Implemented by `legacy.c`.

## Integration Points
- E-Switch mode switching calls legacy enable/disable.
- Vport lifecycle uses ACL setup/cleanup declarations.
- Statistics paths call the drop-stat query function.

## Risks
- The event macro duplicates the same definition in `legacy.c`; future edits must keep them synchronized.
- The header does not include all type definitions itself, so includer ordering matters.

## Test/Build Signals
- Compile users of the legacy API.
- Runtime validation is successful legacy mode lifecycle and drop-stat reporting.
