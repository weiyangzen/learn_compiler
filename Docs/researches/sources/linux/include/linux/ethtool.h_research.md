# Research: sources/linux/include/linux/ethtool.h

## Purpose
Defines the kernel-facing ethtool driver API, data structures, helper functions, RSS context support, link settings, coalescing/ring capability flags, statistics families, timestamping info, module EEPROM/power controls, and MAC Merge support.

## Important APIs/Data Structures
Major structures include `ethtool_link_ksettings`, `ethtool_keee`, `kernel_ethtool_ringparam`, `kernel_ethtool_coalesce`, RSS types (`ethtool_rxfh_context`, `ethtool_rxfh_param`, `ethtool_rxfh_fields`), stats families, `ethtool_module_eeprom`, `ethtool_mm_state`, `ethtool_mmsv`, `kernel_ethtool_ts_info`, `ethtool_ops`, `ethtool_netdev_state`, and `ethtool_phy_ops`. Helpers cover link masks, RSS indirection resizing, MAC Merge fragment-size conversion, string writing, timestamp info, forced speed maps, and generic link/TS callbacks.

## Control Flow
Userspace ethtool requests are decoded by core code, serialized under RTNL, validated against supported parameter bitmaps, and dispatched to optional driver callbacks in `ethtool_ops` or PHY callbacks. RSS context lifecycle is mediated by core state and driver create/modify/remove hooks. MAC Merge software verification uses a timer/state machine and driver callbacks for mPackets and hardware configuration.

## Dependencies
Includes bitmap, compat, Ethernet, netlink, timer types, ethtool UAPI, generated ethtool netlink UAPI, timestamp UAPI, and RCU list support.

## Integration Points
Integrates net_device drivers, PHY drivers, netlink ethtool, legacy ioctl ethtool, timestamping/PTP, RSS/RXNFC flow steering, module EEPROM access, cable tests, link modes, and MAC Merge.

## Risks
All callbacks are optional, so callers must check support. Supported capability bitmaps must match implemented setters. RSS context arrays combine private data, indirection table, and key with alignment-sensitive offsets. Stats use `ETHTOOL_STAT_NOT_SET` to distinguish unsupported counters from zero.

## Test/Build Signals
Signals include ethtool ioctl/netlink selftests, driver callback validation through `ethtool_check_ops()`, RSS context create/resize/delete tests, coalescing/ring parameter validation, MAC Merge state transitions, and builds with many drivers/PHYs.
