# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sh_devlink.h

## Purpose
This header declares mlx5 shared-devlink lifecycle hooks.

## Important APIs/Data Structures
It declares `mlx5_shd_init()` and `mlx5_shd_uninit()` and includes mlx5 driver definitions. No structures or macros beyond the include guard are defined.

## Control Flow
The header contains no runtime control flow.

## Dependencies
It depends on `linux/mlx5/driver.h` for `struct mlx5_core_dev`.

## Integration Points
Core mlx5 initialization and teardown code include this header to acquire and release the shared devlink instance implemented in `sh_devlink.c`.

## Risks
The API has no stub gating; builds including this header must link the implementation. Callers must pair init/uninit and tolerate init returning success without creating `dev->shd`.

## Test/Build Signals
Compilation validates prototypes. Runtime behavior is covered through `sh_devlink.c` init/uninit paths.
