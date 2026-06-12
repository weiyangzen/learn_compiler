# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/rep/bridge.h

## Purpose
Declares representor bridge offload lifecycle hooks and provides stubs when bridge offload support is disabled.

## Important APIs/Data Structures
Exports `mlx5e_rep_bridge_init(struct mlx5e_priv *priv)` and `mlx5e_rep_bridge_cleanup(struct mlx5e_priv *priv)` under `CONFIG_MLX5_BRIDGE`; otherwise both are empty inline functions.

## Control Flow
Callers can invoke init/cleanup unconditionally during representor or uplink lifecycle. The real implementation registers switchdev/netdevice notifiers and periodic bridge work; stubs make the feature absent at compile time.

## Dependencies
Includes `en.h` for `struct mlx5e_priv`. Real implementation depends on switchdev and eswitch bridge internals.

## Integration Points
Used by representor setup/teardown code to attach optional eswitch bridge offloads.

## Risks
Success of the stub path does not mean bridge offload is available. Callers must not rely on side effects when `CONFIG_MLX5_BRIDGE` is disabled.

## Test/Build Signals
Build should pass with bridge support enabled and disabled. Runtime validation is bridge/switchdev offload behavior only when the config is enabled.
