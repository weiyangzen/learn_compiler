# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/priv.h

## Purpose
This private SF header declares internal command and hardware-table helpers shared between SF manager implementation files.

## Important APIs/Data Structures
It declares firmware command wrappers for SF allocate/deallocate and HCA enable/disable, hardware ID translation `mlx5_sf_sw_to_hw_id()`, hardware table allocation/free/deferred-free helpers, and `mlx5_sf_hw_table_supported()`. It defines no structures.

## Control Flow
The header has no runtime control flow. It links implementation files without exposing the APIs as broad public mlx5 interfaces.

## Dependencies
It depends on `linux/mlx5/driver.h` for `struct mlx5_core_dev` and fixed-width mlx5 types.

## Integration Points
`sf/cmd.c` implements the command declarations. `sf/hw_table.c` implements hardware table declarations. `sf/devlink.c` consumes both groups to implement devlink SF lifecycle.

## Risks
Because this is a private header, declarations must remain synchronized with the implementation files. Callers still need to obey locking and lifecycle contracts even though those contracts are not encoded in the prototypes.

## Test/Build Signals
Compilation catches signature mismatches. Runtime behavior is validated through SF allocation, devlink activation, and deferred-free flows.
