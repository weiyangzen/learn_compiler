# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/base.c

## Purpose
`base.c` implements the shared runtime core for the `rtlwifi` driver family. It initializes mac80211 capabilities, sets up workqueues/timers/rfkill, prepares transmit control blocks, handles rate mapping and aggregation state, manages scan and TX-report queues, processes watchdog and firmware C2H events, recognizes AP vendors, and exports common helpers used by chip and bus drivers.

## Important APIs/Data Structures
The file defines 2.4 GHz and 5 GHz channel/rate tables and `ieee80211_supported_band` templates. Exported initialization APIs include `rtl_init_core`, `rtl_deinit_core`, `rtl_init_rx_config`, `rtl_init_rfkill`, `rtl_deinit_rfkill`, and `rtl_deinit_deferred_work`.

Transmit and rate APIs include `rtl_get_tcb_desc`, `rtlwifi_rate_mapping`, `rtl_mrate_idx_to_arfr_id`, `rtl_tx_mgmt_proc`, `rtl_is_special_data`, `rtl_tx_ackqueue`, `rtl_is_tx_report_skb`, `rtl_set_tx_report`, `rtl_tx_report_handler`, `rtl_check_tx_report_acked`, `rtl_wait_tx_report_acked`, and `rtl_get_hal_edca_param`. Aggregation APIs include `rtl_tx_agg_start`, `rtl_tx_agg_stop`, `rtl_tx_agg_oper`, `rtl_rx_agg_start`, `rtl_rx_agg_stop`, and `rtl_rx_ampdu_apply`.

Frame/work helpers include `rtl_action_proc`, `rtl_beacon_statistic`, `rtl_collect_scan_list`, `rtl_scan_list_expire`, `rtl_c2hcmd_enqueue`, `rtl_c2hcmd_launcher`, `rtl_send_smps_action`, `rtl_phy_scan_operation_backup`, `rtl_find_ie`, `rtl_recognize_peer`, and `rtl_tid_to_ac`.

## Control Flow
Initialization starts in `rtl_init_core`: `_rtl_init_mac80211` publishes bands, HT/VHT capabilities, interface modes, hardware flags, WoWLAN settings, queue counts, rate-control algorithm, regulatory state, locks, lists, skb queues, and deferred work. `_rtl_init_deferred_work` creates a workqueue and initializes watchdog, IPS/LPS, firmware-event, and C2H work items. `rtl_deinit_core` drains C2H, scan, and TX-report queues and destroys the workqueue.

The TX path uses `rtl_get_tcb_desc` to map mac80211 rate information into hardware rates, driver-rate flags, fallback policy, RTS/CTS/CTS-to-self protection, bandwidth, SGI, short preamble, multicast/broadcast state, rate-table IDs, and TX report requests. Special data detection parses LLC/SNAP EtherTypes and treats DHCP, ARP, and EAPOL as power-save-sensitive traffic, leaving LPS and notifying Bluetooth coexistence as needed.

Aggregation control stores per-TID TX/RX states in `rtl_sta_info`. RX aggregation may be rejected or limited by Bluetooth coexistence. BA action processing can inject a synthetic DELBA into mac80211 when an ADDBA request arrives while RX aggregation is already open.

The watchdog timer queues `rtl_watchdog_wq_callback` every `RTL_WATCH_DOG_TIME`. The callback computes rolling traffic averages, updates busy-traffic flags, controls LPS entry/exit, invokes chip DM watchdog hooks, detects lost beacons and triggers connection loss, runs coexistence periodic work, expires scan-list entries, and times out TX-report queue entries.

C2H handling fast-paths selected commands, otherwise queues firmware messages for `rtl_c2hcmd_wq_callback`. `rtl_c2h_content_parsing` dispatches debug, TX report, rate-adaptation report, BT info, and BT MP notifications to common handlers or chip/coexistence operations.

## Dependencies
The file depends on local rtlwifi headers `wifi.h`, `rc.h`, `base.h`, `efuse.h`, `cam.h`, `ps.h`, `regd.h`, and `pci.h`. It uses mac80211/cfg80211 structures and helpers, Linux timers/workqueues/sk_buff/list/spinlock/mutex APIs, IP/UDP header parsing, module init/exit hooks, and chip-specific operation tables reached through `rtlpriv->cfg->ops`.

## Integration Points
`base.c` is linked into `rtlwifi.o` and exports GPL symbols to PCI/USB bus code and chip modules. It integrates upward with mac80211 through `ieee80211_hw`, TX status, RX injection, connection-loss reporting, rfkill polling, supported bands, and action frame generation. It integrates downward with chip code through HAL callbacks (`get_hw_reg`, `set_hw_reg`, `dm_watchdog`, `c2h_command_handle`, optional RA report handling, radio checking) and with Bluetooth coexistence through `btc_ops`.

## Risks
The file is concurrency-heavy: watchdog work, C2H queues, scan lists, TX-report queues, timers, rfkill polling, and mac80211 callbacks can interleave. Missing locks or stale sk_buffs can produce leaks, false TX failures, or use-after-free conditions. Rate and descriptor decisions rely on `rtlpriv->cfg->maps` and `spec_ver`; wrong mappings can break throughput or association. Packet parsing in special-data detection assumes enough frame data for EtherType/IP/UDP inspection and is sensitive to encryption header offsets. Watchdog roaming logic can force reconnects if beacon accounting is wrong.

## Test/Build Signals
Compile signals include successful `rtlwifi.o` link and no missing exports for chip modules. Runtime smoke tests should cover module load/unload, rfkill changes, association in station mode, AP/adhoc/mesh where supported, HT/VHT TX, AMPDU start/stop, DHCP/ARP/EAPOL traffic while power save is enabled, firmware C2H TX reports, scan-list aging, and watchdog reconnect behavior. Bluetooth coexistence configurations need specific tests because they alter special-packet handling and RX AMPDU policy.
