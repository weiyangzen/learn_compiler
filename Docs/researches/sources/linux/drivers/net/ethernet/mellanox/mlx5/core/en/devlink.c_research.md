# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/devlink.c

## Purpose
Provides Ethernet-specific devlink allocation and devlink-port registration helpers for mlx5e netdev instances.

## Important APIs/Data Structures
- `mlx5e_create_devlink()` allocates a devlink containing `struct mlx5e_dev`, registers it, and stores the netdev pointer.
- `mlx5e_destroy_devlink()` unregisters and frees the devlink.
- `mlx5e_devlink_port_register()` and `_unregister()` manage `struct devlink_port`.
- `mlx5e_devlink_ops` is currently an empty ops table.

## Control Flow
Create allocates devlink private space, sets netdev, registers the devlink, and returns the private mlx5e device. Port registration builds Ethernet port attributes from PF/VF/SF role and vport number, then registers the port and links it to the netdev.

## Dependencies
Depends on devlink core, mlx5e netdev state, and eswitch/vport role helpers.

## Integration Points
Used by mlx5e netdev lifecycle code to expose Ethernet ports to devlink independently from the core device devlink.

## Risks
Port attributes must match function role and vport identity, or userspace sees wrong PF/VF/SF metadata. Devlink registration order must pair with netdev setup/teardown to avoid dangling netdev-port links.

## Test/Build Signals
Build with devlink and mlx5e. Runtime signals include visible devlink ports with correct attributes and clean unregister during netdev removal.
