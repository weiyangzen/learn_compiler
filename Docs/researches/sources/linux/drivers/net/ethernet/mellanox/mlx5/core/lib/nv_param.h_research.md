# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/nv_param.h

## Purpose
This header exposes mlx5 nonvolatile devlink parameter registration functions.

## Important APIs/Data Structures
It declares `mlx5_nv_param_register_dl_params(struct devlink *devlink)` and `mlx5_nv_param_unregister_dl_params(struct devlink *devlink)`. No new data structures are exported; devlink and mlx5 core device state are accessed by the implementation.

## Control Flow
Callers register parameters during devlink/device setup and unregister them during teardown. The implementation internally skips non-PF devices, so callers do not need a separate PF guard if they use this API.

## Dependencies
The header includes mlx5 driver definitions and the local `devlink.h` wrapper so the `struct devlink` type and mlx5 device helpers are available.

## Integration Points
`main.c` and devlink setup paths can include this header to attach persistent firmware-backed devlink parameters to mlx5 PFs.

## Risks
The header is small, but it couples callers to devlink lifetime: unregister must happen before devlink memory is freed and after registration has completed.

## Test/Build Signals
Build should confirm devlink declarations are visible. Runtime validation belongs to `nv_param.c`: PF registration should expose parameters, while non-PF registration should be a no-op.
