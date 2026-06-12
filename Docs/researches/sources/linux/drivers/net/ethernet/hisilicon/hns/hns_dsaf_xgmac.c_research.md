# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_xgmac.c

## Purpose
`hns_dsaf_xgmac.c` provides the 10G XGMAC implementation for the HNS DSAF MAC abstraction. It builds a `struct mac_driver` vtable that can reset, enable/disable, configure pause/pad/CRC/frame length, query link/info, collect stats, and dump XGMAC registers.

## Important APIs/Data Structures
The file exports `hns_xgmac_config()`, which allocates and fills a `struct mac_driver`. Internal helpers include TX/RX enable toggles, LF/RF insertion control, FEC control, exception interrupt masking, pause-frame configuration, pause MAC address programming, max-frame configuration, info/link queries, register dumping, stats updating, string/count callbacks, and free/reset. `g_xgmac_stats_string[]` maps ethtool stat names to offsets in `struct mac_hw_stats`.

## Control Flow
`hns_xgmac_config()` receives `struct hns_mac_cb` and `struct mac_params`, allocates a driver object, copies identity/MMIO fields, and assigns all callback pointers. `hns_xgmac_init()` resets the selected XGE port via DSAF misc ops, initializes LF/RF control, masks exception interrupts, disables PMA FEC, and disables RX/TX. Enable/disable callbacks manipulate XGMAC enable bits and LF insertion. Stats update reads all 64-bit hardware counters into the MAC callback stats structure; get-stats then copies those fields based on the stat string table. Register dump reads base config, MAC, PCS, PMA, and 64-bit counter registers into a fixed 214-entry buffer.

## Dependencies
The file includes `linux/io-64-nonatomic-hi-lo.h`, `linux/of_mdio.h`, DSAF main/MAC/XGMAC headers, and `hns_dsaf_reg.h`. It depends on DSAF misc reset operations, `mac_driver`/`hns_mac_cb` definitions, `struct mac_hw_stats`, ethtool string helpers, and MMIO access helpers including `hns_mac_reg_read64()`.

## Integration Points
The DSAF MAC layer calls `hns_xgmac_config()` when a port needs a 10G MAC driver. Higher-level AE/netdev/ethtool code interacts through the generic MAC callbacks rather than XGMAC-specific functions. Pause configuration, link status, max frame length, and stats are surfaced to HNS ethtool operations through AE aggregation.

## Risks
The driver assumes 10G full-duplex behavior in `hns_xgmac_get_info()` and does not implement autoneg, loopback, or adjust-link callbacks. Register dump indices and `HNS_XGMAC_DUMP_NUM` must stay synchronized. Stats are direct snapshots, not accumulated deltas in this file, so consumers must understand counter semantics. Reset timing uses fixed sleeps; insufficient hardware settle time would show as link or register readiness failures.

## Test/Build Signals
Build signals include successful compilation with the DSAF MAC abstractions. Runtime validation includes XGE port reset without errors, link status reads matching carrier behavior, ethtool pause and frame-length operations affecting registers, ethtool stats strings/counts matching `g_xgmac_stats_string[]`, and register dumps returning 214 entries with end sentinels.
