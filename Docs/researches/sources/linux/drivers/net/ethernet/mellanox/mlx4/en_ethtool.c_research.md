# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/en_ethtool.c

## Purpose
`en_ethtool.c` implements the mlx4 Ethernet driver's `ethtool_ops` surface. It reports driver and firmware identity, link modes, statistics, self-tests, interrupt moderation, pause settings, ring sizing, RSS hash configuration, ntuple flow steering, channel counts, timestamp capabilities, private flags, tunables, module EEPROM data, WoL, and port beacon control.

## Important APIs/data structures
The exported objects are `mlx4_en_moderation_update()`, `mlx4_en_init_ptys2ethtool_map()`, and `mlx4_en_ethtool_ops`. Local data includes `mlx4_en_priv_flags`, `main_strings`, `mlx4_en_test_names`, `struct bitmap_iterator`, `struct ptys2ethtool_config`, and flow-rule helpers that build `struct mlx4_net_trans_rule` plus `struct mlx4_spec_list` chains. The file uses `priv->stats_bitmap`, `priv->ethtool_rules`, `priv->ethtool_list`, `priv->rss_key`, `priv->rss_hash_fn`, `priv->prof`, `priv->rx_ring`, `priv->tx_ring`, and `priv->port_state` as the backing state for user-visible ethtool operations.

## Control flow
Statistics calls use `mlx4_en_get_sset_count()`, `mlx4_en_get_strings()`, and `mlx4_en_get_ethtool_stats()` to walk the stats bitmap and append per-ring counters under `stats_lock`. Link settings call `mlx4_en_QUERY_PORT()`, prefer PTYS register conversion when `MLX4_DEV_CAP_FLAG2_ETH_PROT_CTRL` is present, and fall back to a default 10G view. Mutating operations commonly validate input, update profile/private state, then restart or reconfigure the port through `mlx4_en_stop_port()`, `mlx4_en_start_port()`, `mlx4_en_try_alloc_resources()`, or `mlx4_en_reset_config()`. Flow steering commands validate masks and locations, translate ethtool flow specs into mlx4 steering specs, attach/detach rules through `mlx4_flow_attach()` and `mlx4_flow_detach()`, and cache rule state by location.

## Dependencies
The file depends on the kernel ethtool, netdevice, bitmap, MII, IPv4, and mlx4 command/device APIs. It calls driver-local functions and state from the mlx4 Ethernet layer, including `mlx4_en_QUERY_PORT()`, `mlx4_en_ex_selftest()`, `mlx4_en_DUMP_ETH_STATS()` indirectly through stats state, `mlx4_en_set_cq_moder()`, `mlx4_en_update_pfc_stats_bitmap()`, `mlx4_en_reset_config()`, `mlx4_en_start_port()`, and `mlx4_en_stop_port()`. Hardware interactions go through mlx4 PTYS access, WoL read/write, port general configuration, PHV, module info, beacon, and flow steering commands.

## Integration points
`mlx4_en_ethtool_ops` is installed on each `net_device` by `mlx4_en_init_netdev()` in `en_netdev.c`. `mlx4_en_init_ptys2ethtool_map()` is called during module init in `en_main.c` before the auxiliary driver is registered. Self-test dispatch enters `en_selftest.c`, while pause, ring, RSS, channel, timestamp, and feature changes feed back into `en_netdev.c` resource replacement and port restart paths. Flow steering rules share `priv->ethtool_list` cleanup with `mlx4_en_stop_port()`.

## Risks
Many setters restart the port or replace resources under `mdev->state_lock`, so lock ordering with rtnl and workqueue paths is important. Flow rule validation only accepts a constrained mask model; relaxing it without matching hardware support could program unintended steering. Stats string order must stay aligned with bitmap positions and structure layouts. PTYS conversion is table driven, so missing link modes can cause incomplete advertising reports. RX VLAN offload and RX timestamping have an explicit conflict path in `mlx4_en_reset_config()`, and ethtool code must preserve it.

## Test/build signals
Build coverage requires `en_ethtool.c` to compile with the current kernel ethtool signatures, especially `ethtool_rxfh_param`, `kernel_ethtool_coalesce`, and timestamp APIs. Runtime signals include `ethtool -S`, `ethtool -i`, `ethtool -k/-K`, `ethtool -c/-C`, `ethtool -g/-G`, `ethtool -l/-L`, `ethtool -n/-N`, `ethtool --show-priv-flags`, module EEPROM reads, and `ethtool -t`. Link-mode changes, RSS changes, channel changes, and ring changes should be checked on an up interface because they exercise stop/start paths.
