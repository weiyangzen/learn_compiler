# Research: sources/linux/drivers/net/vmxnet3/vmxnet3_ethtool.c

## Purpose
`vmxnet3_ethtool.c` implements the vmxnet3 ethtool and feature-management surface. It reports driver and queue statistics, dumps selected registers/ring state, controls Wake-on-LAN, ring sizing, RSS hash fields and indirection, interrupt coalescing, channel counts, link settings, and netdev feature updates.

## Important APIs/Data Structures
- `vmxnet3_set_ethtool_ops()` installs the file-local `vmxnet3_ethtool_ops` table.
- `vmxnet3_get_stats64()` is exported to the core netdev ops and aggregates device-maintained `UPT1_TxStats`/`UPT1_RxStats` plus driver queue drop counters.
- `struct vmxnet3_stat_desc` tables describe ethtool statistic names and offsets for TX queues, RX queues, and global adapter stats.
- `vmxnet3_fix_features()`, `vmxnet3_features_check()`, and `vmxnet3_set_features()` validate and apply LRO, RX checksum, VLAN RX, and tunnel offload features.
- `vmxnet3_get_ringparam()` and `vmxnet3_set_ringparam()` expose and change TX/RX/data-ring sizes.
- RSS control is split across `vmxnet3_get_rss_hash_opts()`, `vmxnet3_set_rss_hash_opt()`, `vmxnet3_get_rss()`, and `vmxnet3_set_rss()` when `VMXNET3_RSS` is available.
- `vmxnet3_get_coalesce()` and `vmxnet3_set_coalesce()` manage disabled, adaptive, static, and rate-based coalescing modes.

## Control Flow
EtHTool calls enter through `vmxnet3_ethtool_ops`. Statistics paths first ask the device to refresh shared stats with `VMXNET3_CMD_GET_STATS`, then walk the per-queue shared stats and driver stats arrays. Register dump uses BAR reads plus in-memory ring state and must stay aligned with the documented register-dump version.

Feature changes compare requested features with current `netdev->features`, update the vmxnet3 shared `uptFeatures` bits, optionally negotiate tunnel offload capability bits through device capability registers, and send `VMXNET3_CMD_UPDATE_FEATURE`. Ring resizing validates alignment and version constraints, serializes against reset work, quiesces and resets a running device, destroys queues, attempts to recreate with requested sizes, falls back to defaults on allocation failure, and reactivates or force-closes on unrecoverable failure.

RSS hash-field updates validate flow types and allowed hash components, adjust vmxnet3 RSS field bits, update capability bits for newer devices, issue `VMXNET3_CMD_SET_RSS_FIELDS`, and cache what the device actually applied. Coalescing updates validate mutually exclusive modes, write the coherent coalescing config, and sends `VMXNET3_CMD_SET_COALESCE` while running.

## Dependencies
- Core vmxnet3 adapter, queue, stats, feature, and command definitions from `vmxnet3_int.h`.
- XDP state via `vmxnet3_xdp_enabled()` because LRO must be disabled when XDP is active.
- Linux ethtool, netdev feature, RSS, coalescing, VXLAN, Geneve, SKB encapsulation, and PCI naming APIs.
- vmxnet3 BAR register commands and UPT shared-stat layouts.

## Integration Points
- Installed by `vmxnet3_probe_device()` after the netdev ops are assigned.
- Shares reset/queue lifecycle helpers with the core driver when changing ring sizes.
- Coordinates tunnel offload capabilities with packet feature checks in TX and with device capability registers negotiated during probe.
- Exposes XDP-related stats collected in `vmxnet3_xdp.c` through ethtool statistics arrays.
- Provides `ndo_get_stats64` support used by rtnetlink and common network statistics tooling.

## Risks
- Statistic descriptors assume 64-bit counter fields at fixed offsets; struct layout changes require descriptor updates.
- Register dump format is versioned; adding/removing dumped values requires both length/version updates and userspace ethtool decoder support.
- Ring resizing is disruptive and resource-heavy; partial failure can close the device after default-size fallback fails.
- RSS field programming may not be accepted exactly as requested by the device, so the code must read back and cache applied fields.
- XDP and LRO are mutually incompatible; feature paths must consistently clear LRO when XDP is enabled.
- Tunnel offload decisions depend on vmxnet3 revision, destination UDP port, and capability bits; over-advertising can produce bad checksum or segmentation behavior.

## Test/Build Signals
- Build coverage follows `CONFIG_VMXNET3`, with RSS-specific callbacks gated by `CONFIG_PCI_MSI` through `VMXNET3_RSS`.
- EtHTool smoke tests should cover `ethtool -i`, `-S`, `-d`, `-k/-K`, `-g/-G`, `-c/-C`, `-l`, `-x/-X`, RSS hash field get/set, and WOL get/set.
- Runtime validation should confirm device stats refresh, ring resize while down and running, fallback behavior under allocation failure, feature toggles reflected in hardware commands, and LRO rejection while XDP is attached.
