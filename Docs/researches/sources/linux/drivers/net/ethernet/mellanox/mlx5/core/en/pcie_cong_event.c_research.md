# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/pcie_cong_event.c

## Purpose
Implements PCIe congestion event monitoring for mlx5e. It creates a firmware general object configured with inbound/outbound thresholds, handles object-change notifications, and exposes transition counters through an ethtool stats group.

## Important APIs/Data Structures
`struct mlx5e_pcie_cong_thresh` stores low/high thresholds. `struct mlx5e_pcie_cong_stats` stores inbound/outbound high/low transition counters plus stale events. `struct mlx5e_pcie_cong_event` owns the object id, notifier, work item, last state, stats, and `priv` pointer. Public APIs are init and cleanup.

## Control Flow
Init checks firmware support, reads driverinit devlink threshold parameters, validates low < high for both directions, allocates state, creates the firmware PCIe congestion object, registers an object-change notifier, and stores it in `priv->cong_event`. The notifier queues work. The worker queries the object, computes state changes relative to the last state, increments high/low transition counters or stale-event counter, and stores the new state. Cleanup unregisters, cancels work, destroys the object, and frees memory.

## Dependencies
Depends on `../devlink.h`, `en.h`, `pcie_cong_event.h`, mlx5 general object commands, devlink driverinit params, EQ notifier support, and mlx5e ethtool stats macros.

## Integration Points
Adds the `pcie_cong` stats group conditionally when `priv->cong_event` exists. Uses devlink parameters for thresholds and firmware object-change events for notification.

## Risks
Threshold validation disables the feature on invalid config. Query errors drop events without stats updates. Stale events are expected when firmware sends an event but queried state does not differ. Cleanup must clear `priv->cong_event` before unregistering to hide stats during teardown.

## Test/Build Signals
Build requires PCIe congestion general-object definitions and devlink params. Runtime signals include successful object creation, notifier registration, ethtool stats presence, and counters changing when congestion state crosses thresholds.
