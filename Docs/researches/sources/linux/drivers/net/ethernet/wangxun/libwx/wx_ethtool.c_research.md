# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_ethtool.c

## Purpose

This file implements the common ethtool support shared by Wangxun libwx Ethernet drivers. It exposes statistics, driver identity, link settings, wake-on-LAN, pause parameters, ring sizing, interrupt coalescing, channel count, RSS configuration, message level control, timestamp capability reporting, PTP timestamp statistics, and a VF-specific ethtool operation table.

## important APIs/data structures

- `struct wx_stats` plus `wx_gstrings_stats`, `wx_gstrings_fdir_stats`, and `wx_gstrings_rsc_stats` describe exported statistic names and offsets inside `struct wx`.
- `wx_get_sset_count`, `wx_get_strings`, and `wx_get_ethtool_stats` implement the `ETH_SS_STATS` string/count/value contract.
- `wx_get_drvinfo`, `wx_nway_reset`, `wx_get_link_ksettings`, and `wx_set_link_ksettings` bridge ethtool to PCI identity and phylink link management.
- `wx_get_coalesce` and `wx_set_coalesce` translate ethtool coalescing fields into `wx->rx_itr_setting`, `wx->tx_itr_setting`, `wx->adaptive_itr`, `q_vector->itr`, and hardware EITR writes.
- `wx_get_channels` and `wx_set_channels` expose RSS/FDIR channel counts through `wx->ring_feature`.
- RSS helpers include `wx_rss_indir_size`, `wx_get_rxfh_key_size`, `wx_get_rxfh`, `wx_set_rxfh`, `wx_get_rxfh_fields`, and `wx_set_rxfh_fields`.
- `wx_ethtool_ops_vf` is the reduced VF operation table installed by `wx_set_ethtool_ops_vf`.

## control flow

- Statistics requests first call `wx_update_stats`, then copy global counters by offset and per-ring counters under `u64_stats_fetch_begin/retry`.
- Driver-info reporting derives statistic count from queue count and capability flags, then fills driver, firmware, and PCI bus strings.
- Link and pause operations are forwarded to phylink, while WOL reads/writes `wx->wol` and the `WX_PSR_WKUP_CTL` register.
- Coalescing updates validate requested limits per MAC type, toggle adaptive ITR state, update all q_vectors, write EITR registers through `wx_write_eitr`, and possibly reset RSC state through `wx_update_rsc`.
- Channel changes validate the requested combined count, update RSS/FDIR limits, and call `wx->setup_tc` to rebuild queue topology.
- RSS indirection/key changes update the software tables and push them to hardware through `wx_store_reta` and `wx_store_rsskey`; RSS flow-field changes update `wx->rss_flags` and call `wx_config_rss_field`.
- Timestamp reporting advertises supported software/hardware timestamping modes and uses `ptp_clock_index` when a PHC is registered.

## Dependencies

- Linux ethtool, netdevice, PCI, PHY/phylink, PTP, and timestamping APIs.
- Internal libwx state from `wx_type.h`, hardware helpers from `wx_hw.h`, and queue/ITR helpers from `wx_lib.h`.
- Hardware capability flags such as `WX_FLAG_FDIR_CAPABLE`, `WX_FLAG_RSC_CAPABLE`, and `WX_FLAG_SRIOV_ENABLED` gate optional outputs.
- Register access for WOL and helper calls in other libwx files perform the actual hardware programming.

## integration points

- PF drivers can compose their `struct ethtool_ops` from these exported functions, while VF drivers can use `wx_set_ethtool_ops_vf`.
- `wx_set_channels` integrates ethtool channel changes with the driver's traffic-class setup callback.
- RSS and coalescing controls integrate with `wx_hw.c` register programming and `wx_lib.c` q_vector interrupt moderation.
- Timestamp operations integrate with `wx_ptp.c` by reporting PHC index and timestamp statistics maintained by the PTP path.

## Risks

- Statistic count and string ordering must exactly match the value ordering in `wx_get_ethtool_stats`; capability-conditional FDIR/RSC blocks make off-by-one errors easy.
- `WX_NUM_RX_QUEUES` intentionally aliases `netdev->num_tx_queues`; this assumes symmetric allocation and may be misleading if future drivers diverge.
- Coalescing changes can disable or re-enable RSC and may trigger a device reset, so invalid thresholds can affect receive aggregation.
- RSS field validation requires IP source and destination bits; callers that request only L4 hashing will receive `-EINVAL`.
- VF ethtool support is intentionally limited and reports fixed full-duplex speed from `wx->speed`, not full PF link negotiation state.

## test/build signals

- Build signal: all exported symbols must match declarations in `wx_ethtool.h` and users in PF/VF drivers.
- Runtime signal: `ethtool -S` should show global, FDIR/RSC when enabled, and per-queue counters in the same order as `wx_get_strings`.
- Runtime signal: `ethtool -c/-C`, `-l/-L`, `-x/-X`, `-n/-N` RSS fields, and `--show-time-stamping` exercise the major paths.
- Failure signal: invalid coalescing limits, unsupported RSS hash function, bad channel counts, and unsupported WOL return `-EINVAL` or `-EOPNOTSUPP`.
