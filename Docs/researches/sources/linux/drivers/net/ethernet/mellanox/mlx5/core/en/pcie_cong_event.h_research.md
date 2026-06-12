# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/pcie_cong_event.h

## Purpose
Declares lifecycle hooks for mlx5e PCIe congestion event monitoring.

## Important APIs/Data Structures
Exports `mlx5e_pcie_cong_event_init(struct mlx5e_priv *priv)` and `mlx5e_pcie_cong_event_cleanup(struct mlx5e_priv *priv)`. The event state structure is private to the implementation.

## Control Flow
Callers initialize during netdev/device setup and cleanup during teardown. The implementation internally checks firmware support and can become a no-op on unsupported devices.

## Dependencies
Relies on callers having `struct mlx5e_priv` in scope. Implementation depends on devlink threshold parameters, firmware general objects, and EQ notifiers.

## Integration Points
Used by mlx5e lifecycle code to optionally populate `priv->cong_event`, which also controls ethtool stat-group visibility.

## Risks
Since init may return zero without enabling the feature on unsupported hardware, callers must not assume `priv->cong_event` is non-null after success.

## Test/Build Signals
Compile validates prototypes. Runtime checks should cover unsupported hardware, invalid threshold parameters, successful init, event processing, stats visibility, and cleanup.
