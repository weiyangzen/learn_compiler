# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_ethtool.c

## Purpose
`hns_ethtool.c` implements ethtool operations for the HNS netdev driver. It exposes link settings, pause parameters, coalescing, channel counts, driver info, self-tests, stats, strings, register dumps, LED identification, nway reset, RSS get/set, and RX ring count.

## Important APIs/Data Structures
The file exports `hns_ethtool_set_ops()`, which assigns `hns_ethtool_ops` to a netdev. Key callbacks include `hns_nic_get_link_ksettings()`, `hns_nic_set_link_ksettings()`, `hns_nic_self_test()`, `hns_get_ethtool_stats()`, `hns_get_strings()`, `hns_get_sset_count()`, `hns_get_regs()`, `hns_get_regs_len()`, `hns_get_coalesce()`, `hns_set_coalesce()`, RSS callbacks, and LED helpers. Loopback test labels are stored in `hns_nic_test_strs`.

## Control Flow
Link getters combine PHY state and AE hardware status, then fill ethtool link-mode data from PHY and HNAE capabilities. Link setters validate XGMII/SGMII constraints and call PHY or AE adjust-link operations. Offline self-test sets testing state, closes the netdev if needed, runs supported MAC/SerDes/PHY loopback setup, sends a generated packet through ring 0, polls RX/TX rings manually, tears loopback down, resets hardware, and reopens if needed. Stats update first calls AE `update_stats()`, copies netdev stats, then appends AE driver stats. Register/RSS/coalesce/pause callbacks are mostly thin validation and delegation to AE ops.

## Dependencies
The file includes Linux ethtool/netdev/PHY/module/platform functionality through `hns_enet.h`. It depends heavily on `struct hns_nic_priv`, `struct hnae_handle`, HNAE AE ops, PHYLIB helpers, and netdev queue/ring helpers from `hns_enet.c`, including `hns_nic_net_xmit_hw()` and reset/reinit helpers.

## Integration Points
The ethtool table is installed by `hns_nic_dev_probe()` through `hns_ethtool_set_ops()`. Its callbacks are user-facing control surfaces for AE/DSAF/MAC/PPE/RCB functionality. Stats and strings must align with the AE-provided counts and data. Self-tests temporarily take ownership of netdev state and use the same TX/RX ring machinery as normal traffic.

## Risks
Several callbacks assume `priv->ae_handle` and AE ops are valid; null checks vary by path. Offline loopback modifies device state, promiscuous mode, PHY loopback, and rings, so failures must restore state carefully. RSS is rejected on v1 hardware, and only `ETH_RSS_HASH_TOP` or no-change are accepted. Coalescing requires equal TX/RX usecs and delegates range checking to AE ops. PHY page switching for MDIX and LEDs must restore the copper page to avoid confusing later PHY accesses.

## Test/Build Signals
Build signals include matching the current kernel ethtool callback signatures. Runtime validation includes `ethtool -i`, `ethtool -k`, link get/set, pause/coalesce get/set, `ethtool -S` string/data count consistency, `ethtool -d` register dump length, offline self-test behavior, LED identify behavior with and without PHY, and RSS get/set success on v2 but rejection on v1.
