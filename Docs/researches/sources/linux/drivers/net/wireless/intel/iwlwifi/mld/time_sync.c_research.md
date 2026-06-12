# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/time_sync.c

## Purpose
`time_sync.c` implements 802.11 timing-measurement/FTM time synchronization support for the MLD driver. It configures a single firmware time-sync peer, queues matching timing frames, attaches hardware timestamps from firmware notifications, and reports frames through mac80211 RX/TX status paths.

## Important APIs/Data Structures
Public APIs are `iwl_mld_time_sync_config()`, `iwl_mld_time_sync_fw_config()`, `iwl_mld_deinit_time_sync()`, `iwl_mld_time_sync_frame()`, `iwl_mld_handle_time_msmt_notif()`, and `iwl_mld_handle_time_sync_confirm_notif()`. `struct iwl_mld_time_sync_data` stores RCU lifetime, peer address, active protocol mask, and an SKB queue.

## Control Flow
Configuration rejects unsupported protocol bits and a second active peer with a different address, deinitializes old state, allocates new state, and sends `WNM_80211V_TIMING_MEASUREMENT_CONFIG_CMD`. TX/RX frame interception queues timing-measurement or FTM frames for the configured peer. Firmware measurement/confirm notifications search the queue by peer address and dialog token, discard unmatched older SKBs, translate firmware 10 ns timestamps through PTP adjustment, write SKB hardware timestamp fields, and report the frame via `ieee80211_rx_napi()` or `ieee80211_tx_status_ext()`.

## Dependencies
The file depends on `mld.h`, `hcmd.h`, `ptp.h`, `time_sync.h`, Linux 802.11 frame helpers, SKB queues, RCU, PTP adjustment locking, and DATA_PATH firmware time-sync commands/notifications.

## Integration Points
It integrates with PTP clock adjustment (`mld->ptp_data`), mac80211 RX/TX status reporting, firmware timing measurement notifications, and any frame path that calls `iwl_mld_time_sync_frame()` before normal handling.

## Risks
Firmware supports only one peer, so multi-peer time sync requests return `-ENOBUFS`. Notification/frame order assumptions are explicit; missing notifications cause older SKBs to be dropped. Queue operations occur while the time-sync object is RCU-protected, so lifetime and dequeue behavior are sensitive.

## Test/Build Signals
No listed KUnit suite covers time sync. Build signals include firmware command/notification structure availability and mac80211 timestamp APIs. Runtime signals are successful config command, matched dialog-token notifications, and timestamped RX/TX reports.
