# Research: sources/linux/drivers/net/wireless/ath/ath6kl/main.c

## Purpose
`main.c` contains the central ath6kl netdev and WMI event logic. It manages AP station records, connect/disconnect transitions, diagnostic reads/writes, firmware log extraction, AP power-save events, target statistics, multicast filters, and net_device operation registration.

## Important APIs/Data Structures
- `ath6kl_find_sta()` and `ath6kl_find_sta_by_aid()` locate `struct ath6kl_sta` records in `ar->sta_list`.
- `ath6kl_add_new_sta()`, `ath6kl_remove_sta()`, and `ath6kl_sta_cleanup()` maintain AP peer state, PS queues, WPA/WAPI IE storage, AID bitmaps, AP stats, and aggregation state.
- Cookie APIs (`ath6kl_cookie_init()`, `ath6kl_alloc_cookie()`, `ath6kl_free_cookie()`, `ath6kl_cookie_cleanup()`) provide the tx context pool used by `txrx.c`.
- Diagnostic APIs (`ath6kl_diag_read32()`, `ath6kl_diag_write32()`, `ath6kl_diag_read()`, `ath6kl_diag_write()`) wrap HIF diagnostic windows.
- WMI event handlers include `ath6kl_ready_event()`, `ath6kl_connect_event()`, `ath6kl_disconnect_event()`, `ath6kl_scan_complete_evt()`, `ath6kl_pspoll_event()`, `ath6kl_dtimexpiry_event()`, and stats/tx-power/wakeup handlers.
- `init_netdev()` installs `ath6kl_netdev_ops` and configures headroom and checksum features.

## Control Flow
When firmware reports ready, `ath6kl_ready_event()` records MAC/version/capability data and wakes the boot waitqueue. Connection events notify cfg80211, update VIF BSSID/channel, carrier state, aggregation state, and BSS filters. AP mode has separate BSS-start and station-connect handlers that install delayed WEP/WPA/WAPI keys and notify cfg80211 of new stations.

Disconnect handling diverges by network type. AP disconnect removes one or all stations, purges multicast PS queues when the last station leaves, clears PVB state, and notifies cfg80211. STA/IBSS disconnect reports cfg80211 disconnect, resets aggregation, updates reconnect flags, carrier and netif queues, clears BSSID/channel, and flushes data TX endpoints. Multicast filter changes compare the current netdev list with `vif->mc_filter`, issuing WMI add/delete commands to keep firmware synchronized.

## Dependencies
The file depends on internal cfg80211 wrappers, WMI commands/events, HIF diagnostic operations, target debug-log structures from `target.h`, tx/rx aggregation helpers from `txrx.c`, and Linux net_device/cfg80211/skbuff/timer/list primitives.

## Integration Points
- `init.c` waits for `ath6kl_ready_event()` during hardware start and calls diagnostic wrappers for host-app-area setup.
- `txrx.c` uses station lookup, cookie pool, endpoint mapping, and disconnect cleanup paths.
- `recovery.c` and removal paths rely on disconnect and stop behavior indirectly through cfg80211/VIF cleanup.
- Firmware log collection reads target ring buffers and forwards payloads to debug handling.
- `init_netdev()` is the netdev-facing bridge from ath6kl core setup to Linux networking.

## Risks
Station cleanup touches multiple queues and stats under mixed locks; regressions can leak management buffers or leave stale AID/PVB state. Disconnect and channel-switch logic has concurrent VIF side effects through `ar->want_ch_switch` and `ar->last_ch`. Multicast filter updates can partially apply if a WMI command fails mid-sync. Diagnostic reads require 4-byte aligned lengths. AP mode power-save events assume station state remains valid while queued frames are re-injected.

## Test/Build Signals
Build signals include successful compilation of cfg80211 and net_device ops against current kernel APIs. Runtime signals include ready-event wakeup, carrier transitions, cfg80211 connect/disconnect/new-sta/del-sta notifications, correct AP station stats, multicast filter WMI success, and firmware log reads. Failure signals include unexpected zero/broadcast station addresses, failed WMI key/filter commands, diagnostic window errors, stale stopped queues, and tx/rx stats not advancing.
