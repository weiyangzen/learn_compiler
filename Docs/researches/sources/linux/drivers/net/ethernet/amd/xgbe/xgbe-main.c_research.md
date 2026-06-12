# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-main.c

## Purpose
This is the common module and netdev configuration layer for the AMD XGBE driver. It allocates private state, installs all internal callback tables, derives queue/ring counts, configures netdev features, registers the netdev, registers optional PTP/debugfs support, and coordinates PCI plus platform subdriver registration.

## Important APIs and Data Structures
- `xgbe_alloc_pdata()` allocates an `alloc_etherdev_mq()` netdev with `struct xgbe_prv_data` private storage and initializes locks, completions, and device-state bits.
- `xgbe_set_counts()` initializes callback tables, reads hardware features, and computes Tx/Rx ring and queue counts from CPU count, hardware limits, and platform limits.
- `xgbe_config_netdev()` performs common netdev setup and registration.
- `xgbe_deconfig_netdev()` unregisters debugfs/PTP/netdev and exits the PHY layer.
- `xgbe_mod_init()` and `xgbe_mod_exit()` register/unregister the netdevice notifier and bus drivers.

## Control Flow
Probe code from PCI or platform first allocates `pdata`, fills bus-specific resources and version data, calls `xgbe_set_counts()`, then calls `xgbe_config_netdev()`. Common netdev configuration assigns IRQ/base/MAC address, resets hardware through `hw_if.exit()`, applies default DMA/MTL/pause settings, sets DMA mask, clamps FIFO/descriptor/channel counts, seeds RSS, initializes PHY/MDIO through `pdata->phy_if.phy_init()`, installs netdev/ethtool/DCB ops, sets feature flags, initializes coalescing, registers the netdev, registers the PHC if available, and initializes debugfs.

Module initialization registers the netdev rename notifier, then platform and PCI drivers. Exit unwinds in reverse order. The notifier only reacts to `NETDEV_CHANGENAME` for XGBE netdevs and renames debugfs entries.

## Dependencies
This file depends on Linux module, netdevice, ethernet, DMA, notifier, and feature flag APIs. It relies on internal callback initializers for device, PHY, I2C, and descriptor operations, plus version data selecting the concrete PHY implementation. It also calls external helpers for hardware feature discovery, netdev ops, ethtool ops, DCB ops, UDP tunnel info, coalescing defaults, PTP, and debugfs.

## Integration Points
- PCI and platform probes call `xgbe_alloc_pdata()`, `xgbe_set_counts()`, `xgbe_config_netdev()`, and cleanup with `xgbe_deconfig_netdev()`/`xgbe_free_pdata()`.
- `xgbe-ethtool.c` is integrated by assigning `netdev->ethtool_ops`.
- `xgbe-mdio.c`, `xgbe-i2c.c`, and PHY v1/v2 are integrated through function pointer initialization.
- PTP registration links `xgbe-ptp.c` and timestamp helpers after the netdev is visible.

## Risks
The order of callback installation, hardware feature discovery, and PHY initialization is critical; version data must be present before `xgbe_set_counts()`. Queue counts are constrained by CPUs, hardware, firmware properties, and IRQ counts, so incorrect bus-side resource setup can reduce or overstate available rings. Failure paths after netdev registration must preserve ordering so PTP/debugfs/PHY resources are not leaked.

## Test and Build Signals
Build signals include successful module linkage against all callback providers. Runtime signals include probe success through both PCI and platform paths, expected netdev feature flags, valid RSS defaults, link bring-up after PHY init, debugfs rename after netdev rename, PHC registration when configured, and clean unload without notifier or netdev leaks.
