# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/cmd.c

## Purpose
This file contains thin firmware-command wrappers for subfunction allocation, deallocation, and HCA enable/disable operations.

## Important APIs/Data Structures
The public local APIs are `mlx5_cmd_alloc_sf()`, `mlx5_cmd_dealloc_sf()`, `mlx5_cmd_sf_enable_hca()`, and `mlx5_cmd_sf_disable_hca()`. Each builds fixed-size firmware command input/output arrays using mlx5 command layout macros and targets a hardware function ID.

## Control Flow
Each helper zeroes input/output buffers, sets the relevant opcode, sets `function_id`, and executes the command. Enable and disable also set `embedded_cpu_function` to zero because these commands target SF function IDs rather than EC functions.

## Dependencies
The file depends on `linux/mlx5/driver.h`, SF private declarations in `priv.h`, firmware opcodes (`ALLOC_SF`, `DEALLOC_SF`, `ENABLE_HCA`, `DISABLE_HCA`), and `mlx5_cmd_exec()`.

## Integration Points
`sf/hw_table.c` uses alloc/dealloc when reserving or recycling hardware SF IDs. `sf/devlink.c` uses enable/disable when users set devlink port function state active or inactive.

## Risks
These helpers do no validation of function IDs or lifecycle state. Callers must ensure the ID belongs to an allocated SF and that enable/disable ordering matches VHCA state transitions. The disable helper uses `MLX5_SET(enable_hca_in, ...)` for the embedded CPU field even though the buffer is `disable_hca_in`; this should be watched because it relies on compatible field placement.

## Test/Build Signals
Build coverage verifies command layout names. Runtime signals are command return codes during SF create, delete, activate, and deactivate flows.
