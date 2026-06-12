# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/devlink.h

## Purpose
Declares mlx5 core devlink resource IDs, private parameter IDs, trap bookkeeping structures, and helper prototypes shared across mlx5 core modules.

## Important APIs/Data Structures
- `enum mlx5_devlink_resource_id` and `enum mlx5_devlink_port_resource_id` reserve mlx5 resource IDs.
- `enum mlx5_devlink_param_id` defines driver-specific params after `DEVLINK_PARAM_GENERIC_ID_MAX`.
- `struct mlx5_trap_ctx`, `struct mlx5_devlink_trap`, and `struct mlx5_devlink_trap_event_ctx` describe trap state and notifier payloads.
- `mlx5_core_is_eth_enabled()` reads `DEVLINK_PARAM_GENERIC_ID_ENABLE_ETH` driverinit value.

## Control Flow
This header has no standalone runtime flow. Its inline helper queries devlink param state and returns false on lookup errors.

## Dependencies
Depends on `<net/devlink.h>` and forward-declared `struct mlx5_core_dev`; the inline helper expects `priv_to_devlink()` and devlink params to be available from included mlx5 context.

## Integration Points
Used by `devlink.c`, `dev.c`, Ethernet trap setup, and modules that report or query devlink trap state.

## Risks
Parameter IDs must remain stable and non-overlapping. The inline helper treats missing devlink param state as disabled, so registration order or lookup failures can suppress Ethernet auxiliary-device creation.

## Test/Build Signals
Compile signals catch enum/prototype drift. Runtime validation comes from devlink param visibility and correct Ethernet auxiliary-device enablement.
