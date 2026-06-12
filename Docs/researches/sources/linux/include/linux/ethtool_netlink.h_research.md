# Research: sources/linux/include/linux/ethtool_netlink.h

## Purpose
Declares internal ethtool netlink helpers for cable test notifications/results, aggregate statistics, MAC Merge support checks, and PSE notifications.

## Important APIs/Data Structures
Defines link-mode mask word count, pause stat count, and multicast group enum `ETHNL_MCGRP_MONITOR`. APIs include cable test allocation/free/finish, result/fault/amplitude/pulse/step reporting, aggregate MAC/PHY/control/pause/RMON stats, `ethtool_dev_mm_supported()`, and `ethnl_pse_send_ntf()`. Convenience wrappers default cable-test source to TDR.

## Control Flow
When ethtool netlink is enabled, PHY cable-test code allocates a netlink test context, reports progressive results, and marks completion. Aggregate helpers combine driver/PHY stats for netlink replies. Disabled builds return `-EOPNOTSUPP` or no-op.

## Dependencies
Includes ethtool netlink UAPI, `linux/ethtool.h`, and `linux/netdevice.h`.

## Integration Points
Connects PHY cable-test operations, ethtool netlink command handlers, net_device statistics, MAC Merge capability reporting, and PSE notification delivery.

## Risks
Callers must tolerate disabled stubs. Cable-test result source fields must match UAPI expectations. Aggregate helpers should preserve unsupported-stat sentinels.

## Test/Build Signals
Signals include `CONFIG_ETHTOOL_NETLINK` and stub builds, ethtool netlink cable-test selftests, stats aggregation checks, and PSE notification smoke tests.
