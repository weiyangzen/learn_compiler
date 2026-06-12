# Research: sources/linux/net/ethtool/common.c

## Purpose
This file provides shared ethtool infrastructure used by ioctl and netlink paths: user-visible string tables, link-mode metadata, channel/RSS safety checks, timestamp/PHC discovery helpers, RSS context management helpers, ring parameter configuration, and miscellaneous exported utilities.

## Important APIs and Data Structures
Important exported data includes `netdev_features_strings`, `rss_hash_func_strings`, `tunable_strings`, `phy_tunable_strings`, `link_mode_names`, `link_mode_params`, `netif_msg_class_names`, `wol_mode_names`, timestamp string tables, and `udp_tunnel_type_names`. Important APIs include `convert_legacy_settings_to_link_ksettings()`, `__ethtool_get_link()`, `ethtool_check_max_channel()`, `ethtool_check_rss_ctx_busy()`, `ethtool_rxfh_ctx_alloc()`, `ethtool_check_ops()`, `ethtool_ringparam_get_cfg()`, timestamp info helpers, `ethtool_set_ethtool_phy_ops()`, link mode conversion helpers, and RSS resize/lost notification functions.

## Control Flow
The first half defines stable string and link-mode metadata with static array-size assertions. Channel validation computes maximum referenced RX queues from ntuple rules, RSS contexts, default RSS indirection, and memory-provider settings, then rejects channel counts too low for existing references. Timestamp discovery initializes defaults, consults netdev or PHY providers depending on configured hardware timestamp provider state, annotates PHC source, and always includes software timestamping bits. RSS helpers allocate flexible contexts, detect lost contexts, validate whether indirection tables can shrink/grow without data loss, resize tables, and emit RSS notifications.

## Dependencies
The file depends on ethtool, net timestamping, PHY, RTNL, PTP clock, PHY topology, netdev queue and core device helpers, and local netlink notification helpers. It exports multiple symbols to drivers and other ethtool modules.

## Integration Points
Most ethtool netlink handlers use the string tables and validation helpers. `channels.c` calls `ethtool_check_max_channel()`. RSS handlers and drivers use the context allocation and resize/lost notification APIs. Timestamp handlers use the PHC discovery helpers. `cabletest.c` reaches PHY operations through the global `ethtool_phy_ops` set here.

## Risks
String table indices are ABI-visible and must match kernel enum values; static assertions mitigate size drift but not semantic renames. Channel reduction checks must account for all subsystems that retain queue indices. RSS resize logic must preserve user-configured periodic patterns and avoid data loss. Timestamp selection must avoid breaking legacy precise PHC behavior while supporting newer qualifiers.

## Test and Build Signals
Build signals include static assertion failures for link modes and string table counts. Runtime signals include correct ethtool feature/link mode names, rejected channel reductions when RSS/rxnfc references exist, valid PHC source reporting, and RSS notifications after lost or resized contexts.
