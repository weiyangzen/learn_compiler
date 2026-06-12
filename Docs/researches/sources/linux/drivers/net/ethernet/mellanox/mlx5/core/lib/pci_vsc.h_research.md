# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/pci_vsc.h

## Purpose
This header declares the mlx5 PCI vendor-specific capability gateway API and constants for VSC semaphore access.

## Important APIs/Data Structures
`enum mlx5_vsc_state` defines `MLX5_VSC_UNLOCK` and `MLX5_VSC_LOCK`. `MLX5_VSC_SPACE_SCAN_CRSPACE` identifies the CR-space scan gateway. Public declarations cover VSC initialization, gateway lock/unlock, space selection, fast block reads, and semaphore-space locking. The inline `mlx5_vsc_accessible` reports whether `dev->vsc_addr` was discovered.

## Control Flow
Callers initialize VSC once during PCI setup, check accessibility, lock the gateway, set a space, perform reads or semaphore operations, then unlock. The header does not enforce this order; the implementation assumes callers respect it.

## Dependencies
The header depends on `struct mlx5_core_dev` and kernel integer types. It is consumed by PCI/core and diagnostics paths needing VSC access.

## Integration Points
`main.c` initializes the VSC address. Diagnostics, firmware dump, or reset code can use the API to inspect CR-space or coordinate firmware semaphores.

## Risks
The API leaves lock ownership discipline to callers. Using read or space-selection operations without an initialized `vsc_addr` fails, and forgetting to unlock can block later PCI config access.

## Test/Build Signals
Build should catch missing mlx5 core declarations. Runtime tests should verify `mlx5_vsc_accessible` follows capability discovery and that all callers pair successful locks with unlocks.
