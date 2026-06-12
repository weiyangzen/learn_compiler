# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/diag/reporter_vnic.c

## Purpose
Creates a devlink health reporter that diagnoses vNIC environment counters and reports ICM-related drops or queue/resource pressure.

## Important APIs/Data Structures
- `mlx5_reporter_vnic_create()` / `mlx5_reporter_vnic_destroy()` manage `dev->priv.vnic_reporter`.
- `mlx5_reporter_vnic_diagnose_counters()` emits selected vNIC environment counters into a devlink fmsg.
- `struct mlx5_vnic_diag_stats` provides counter descriptors and whether they indicate ICM pressure.

## Control Flow
Reporter creation registers a devlink health reporter named for vNIC diagnostics. Diagnose callbacks query vport/vNIC environment counters, emit nested fmsg objects, and include ICM diagnostic information when relevant counters are nonzero.

## Dependencies
Depends on devlink health, mlx5 vport counter queries, `en_stats.h` counter metadata, and mlx5 core devlink helpers.

## Integration Points
Core device health setup can create this reporter; devlink health diagnose commands consume its output.

## Risks
Counter availability and semantics depend on firmware capabilities. Diagnose paths must avoid failing the whole reporter when optional counters are absent, and emitted counter names should stay aligned with `en_stats` definitions.

## Test/Build Signals
Build with devlink health and mlx5 diagnostics. Runtime signals are `devlink health diagnose` output for the vNIC reporter and successful reporter cleanup during device removal.
