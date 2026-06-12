# Research: sources/linux/net/ethtool/common.h

## Purpose
This header declares shared ethtool helper data and functions for ioctl and netlink code. It centralizes string-table externs, common constants, and utility prototypes used across the ethtool directory.

## Important APIs and Data Structures
Important constants are `ETHTOOL_DEV_FEATURE_WORDS`, `ETHTOOL_LINK_MODE()`, `__SOF_TIMESTAMPING_CNT`, and `__HWTSTAMP_FLAG_CNT`. Extern data includes feature, RSS hash, tunable, PHY tunable, link mode, message class, WOL, timestamp, and UDP tunnel string tables. Function prototypes cover link state, legacy link settings conversion, channel/RSS validation, RSS context allocation, ring parameter config, timestamp/PHC queries, hardware timestamp qualifier checks, module EEPROM helper calls, MAC merge support, and RSS notifications.

## Control Flow
The header does not implement behavior. It defines the interfaces by which specific ethtool handlers call into `common.c` and by which code can conditionally call `ethtool_rss_notify()` only when ethtool netlink is enabled.

## Dependencies
It includes `linux/netdevice.h` and `linux/ethtool.h` and forward-declares `genl_info` and `hwtstamp_provider_desc`. It depends on `CONFIG_ETHTOOL_NETLINK` for the `ethtool_rss_notify()` inline fallback.

## Integration Points
Every requested ethtool handler that needs common strings or validation includes this header. It is also the local declaration point for global `ethtool_phy_ops` and `ethtool_pse_ops`.

## Risks
Because this header is broadly included, signature changes can break many objects. Incorrect conditional definitions around `CONFIG_ETHTOOL_NETLINK` can create missing-symbol or dead-notification behavior. Constants must remain aligned with kernel enum counts.

## Test and Build Signals
Compiler errors across ethtool objects are the main build signal for drift. Runtime signals are indirect through handlers that use the declared helpers, especially feature bit names, channel validation, timestamp information, and RSS notifications.
