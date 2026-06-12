# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-ethtool.c

## Purpose

`dpaa2-ethtool.c` implements the Ethernet netdevice's ethtool interface. It reports driver and firmware identity, link settings, pause configuration, hardware/driver/MAC statistics, RX flow classification rules, RSS hash fields, PTP timestamp capabilities, RX copybreak tunables, DPIO interrupt coalescing, channel counts, and standardized MAC/RMON/pause/control statistics.

## Important APIs and Data Structures

- `const struct ethtool_ops dpaa2_ethtool_ops` is the exported operations table attached to the netdevice by `dpaa2_eth_netdev_init()`.
- `dpaa2_ethtool_stats` names DPNI hardware statistics pages; `dpaa2_ethtool_extras` names driver, channel, FQ, and buffer-pool counters.
- `dpaa2_eth_get_ethtool_stats()` aggregates DPNI stats, per-CPU driver extras, per-channel stats, instantaneous FQ counts, DPBP buffer counts, and optional DPMAC stats.
- RX classifier helpers translate `ethtool_rx_flow_spec` formats into DPAA2 classification key and mask buffers using `dpaa2_eth_cls_fld_off()`, `dpaa2_eth_cls_key_size()`, `dpaa2_eth_cls_trim_rule()`, and `dpaa2_eth_set_cls()`.
- `dpaa2_eth_update_cls_rule()` maintains `priv->cls_rules` and synchronizes firmware add/remove operations.
- `dpaa2_phc_index` is exported here and initialized to `-1`; PTP probe updates it.

## Control Flow

Link and pause operations first check whether the interface has a PHY/backplane MAC. If so, they delegate to phylink through `priv->mac->phylink` under `mac_lock`. Otherwise, they report or program DPNI link state/options directly through `dpni_set_link_cfg()`.

Statistics flow starts with DPNI pages 0 through 6, skipping pages 4 and 5, tolerating `-EINVAL` for older firmware. It then sums per-CPU extras, sums selected channel stats, queries each FQ's pending frame/byte count, queries each buffer pool count, and finally appends MAC stats if a DPMAC is connected.

RX classification insertion validates rule location and ring cookie, allocates a combined key/mask buffer, fills fields for supported Ethernet, IPv4 user, TCP/UDP/SCTP IPv4, VLAN extension, and MAC extension flows, maps the key buffer for DMA, and calls `dpni_add_fs_entry()` for each traffic class unless the DPNI uses shared FS. Deletion removes the previous firmware entry and clears local state; for no-mask firmware, the active key field set must be consistent across all installed rules.

RSS hash fields are exposed through `get_rxfh_fields` and `set_rxfh_fields`, but the driver intentionally uses one classifier field set for all flow types.

Coalescing reads/writes the DPIO objects associated with channels. Updates are applied per channel and rolled back to the previous first-channel values if an update fails partway through.

## Dependencies

This file depends on the kernel ethtool API, nospec bounds hardening, timestamping definitions, DPNI link/statistics/flow-steering APIs, DPAA2 Ethernet private state and helpers from `dpaa2-eth.h`, and MAC statistics helpers from `dpaa2-mac.c`.

## Integration Points

- Attached to `net_dev->ethtool_ops` by the Ethernet core.
- Uses `dpaa2_mac_get_*()` functions to append DPMAC ethtool strings and stats when a MAC endpoint exists.
- Uses `dpaa2_ptp` and `dpaa2_phc_index` to expose hardware timestamping capabilities.
- Uses DPIO coalescing helpers through channels created in the Ethernet core.
- Programs DPNI flow steering entries that rely on the default/classification key setup in `dpaa2-eth.c`.

## Risks

- The hardware stats names must stay in sync with DPNI statistics page layout; page-size assumptions drive the number of copied counters.
- RX classifier key layout must match `dist_fields` from the core file. Unsupported masks, fields, or mixed key sets on no-mask firmware return errors, but mistakes can install incorrect steering rules.
- `array_index_nospec()` protects rule lookup after bounds checking; removing it would reopen speculative indexing risk.
- Coalescing rollback restores only channels updated before failure, using the first channel as the source of old values.
- MAC stat reads are conditional on runtime endpoint state and must hold `mac_lock`.

## Test and Build Signals

- Build signals include successful export of `dpaa2_ethtool_ops` and `dpaa2_phc_index`, and compatibility with current ethtool callback signatures.
- Runtime validation should cover `ethtool -i`, `ethtool -S`, link settings, pause get/set with and without PHY-backed MACs, coalescing get/set, channel counts, RX copybreak tunables, timestamp info with and without PTP registered, RSS field changes, and insertion/deletion/listing of supported flow steering rules.
- Firmware compatibility testing should include older DPNI versions that lack some stats pages, pause support, flexible hash keys, or key masking.
