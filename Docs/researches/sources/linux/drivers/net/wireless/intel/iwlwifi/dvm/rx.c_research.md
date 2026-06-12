# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/rx.c

## Purpose

This file implements DVM RX notification dispatch and the main handlers for firmware-originated events and received 802.11 frames. It logs firmware errors, handles channel switch/spectrum/PM/beacon notifications, maintains statistics, reacts to RF-kill and missed beacon events, translates RX PHY/MPDU data into mac80211 `ieee80211_rx_status`, and passes received frames into mac80211 through NAPI.

## Important APIs and Data Structures

- `iwl_setup_rx_handlers()`: installs the firmware command/notification handler table in `priv->rx_handlers`.
- `iwl_rx_dispatch()`: common RX entry point from op-mode transport integration. It notifies waiters, updates handler stats, and invokes a registered handler by command ID.
- `iwl_force_rf_reset()`: requests a radio reset via internal short hardware scan when statistics or external triggers require it.
- `iwlagn_rx_statistics()` / `iwlagn_rx_reply_statistics()`: parse normal and Bluetooth statistics notifications, update cached statistics, trigger calibration work, and schedule periodic statistics refresh.
- `iwlagn_rx_reply_rx_phy()`: caches PHY metadata for the next MPDU notification.
- `iwlagn_rx_reply_rx()`: validates MPDU payload, translates firmware status, fills mac80211 RX status, and forwards the packet.
- `iwlagn_set_decrypted_flag()` and `iwlagn_translate_rx_status()`: translate firmware crypto status into mac80211 RX flags or packet drops.
- `iwlagn_rx_noa_notification()`: manages P2P Notice of Absence vendor IE data via RCU.

Key state lives in `struct iwl_priv`: `rx_handlers`, `notif_wait`, `statistics`, `last_phy_res`, `ampdu_ref`, RF-kill bits, scan status bits, `noa_data`, workqueue items, and calibration state.

## Control Flow

RX dispatch starts in `iwl_rx_dispatch()`. It first calls `iwl_notification_wait_notify()` so synchronous command waiters can observe the packet before a handler potentially consumes the RX buffer. It then indexes `priv->rx_handlers[pkt->hdr.cmd]` and invokes the registered handler.

Setup is centralized in `iwl_setup_rx_handlers()`. It registers general notifications, station-add callback, WIPAN NOA handling, statistics handlers, scan handlers via `iwl_setup_rx_scan_handlers()`, RF/card-state handlers, RX PHY/MPDU handlers, block-ack and TX reply handlers, and optional Bluetooth handlers.

Frame receive is split across firmware notifications. `iwlagn_rx_reply_rx_phy()` caches `struct iwl_rx_phy_res` in `priv->last_phy_res` and increments `ampdu_ref`. `iwlagn_rx_reply_rx()` later consumes `REPLY_RX_MPDU_CMD`, validates cached PHY data and packet lengths, checks CRC/FIFO status, maps channel/rate/RSSI/antenna/HT flags into `ieee80211_rx_status`, and calls `iwlagn_pass_packet_to_mac80211()`. That helper handles hardware decryption flags, allocates an skb, copies or page-frags payload data from the RX buffer, lifts passive-channel TX blocking when a matching beacon appears, and finally calls `ieee80211_rx_napi()`.

Statistics notifications parse either `struct iwl_bt_notif_statistics` or `struct iwl_notif_statistics` based on payload length. The handler updates accumulative debugfs statistics when enabled, calls RF-recovery logic if PLCP errors exceed the configured threshold, copies current counters under `statistics.lock`, schedules runtime calibration outside scans, and calls the temperature callback when temperature or HT40 flags change.

Card-state notifications update command-blocked hardware bits, enter or exit critical-temperature kill, track hardware RF-kill state, cancel scans when appropriate, and synchronize rfkill state to wiphy. Missed beacons can reinitialize sensitivity when not scanning.

## Dependencies

This file depends on Linux networking, mac80211 RX/TX status types, NAPI, skb page-frag handling, unaligned/endian helpers, and iwlwifi transport register access. It uses firmware command structures from DVM headers, calibration entry points from `calib.h`, scan functions from `scan.c`, station add callback from `sta.c`, TX/BA handlers declared elsewhere in DVM, and optional Bluetooth coexistence hooks.

## Integration Points

- Transport/op-mode RX feeds packets into `iwl_rx_dispatch()`.
- `scan.c` contributes scan handlers and receives scan cancellation/completion calls.
- `sta.c` contributes `iwl_add_sta_callback()`.
- mac80211 receives completed frames through `ieee80211_rx_napi()` and rfkill updates through `wiphy_rfkill_set_hw_state()`.
- Calibration and thermal management integrate through `run_time_calib_work`, `iwl_init_sensitivity()`, `iwl_tt_enter_ct_kill()`, `iwl_tt_exit_ct_kill()`, and optional temperature callback.
- P2P code can read `priv->noa_data` through RCU.

## Risks

- MPDU handling assumes a valid cached PHY notification arrives before each MPDU. Missing or reordered notifications drop frames.
- RX packet length validation protects against firmware-reported length corruption; any missed bound could expose skb/page-frag misuse.
- Crypto status translation differs by WEP/TKIP/CCMP and software crypto module parameter. Incorrect flags can cause double-decryption, missed MIC errors, or packet drops.
- Statistics parsing is payload-size dependent; firmware ABI changes require exact structure-size updates.
- RF reset is implemented through internal scanning, so scan-state races or association checks can prevent recovery.
- Card-state handling directly writes transport registers and status bits; incorrect sequencing can leave commands blocked or scans stuck.

## Test and Build Signals

Build signals include valid handler signatures, command IDs, endian conversions, and conditional debugfs/debug code. Runtime signals include successful RX handler installation, no "MPDU frame without cached PHY data" logs during normal traffic, sane RSSI/rate reporting in monitor tools, scan cancellation on RF-kill, statistics timer refresh, calibration work after beacon statistics, and correct mac80211 delivery for encrypted and unencrypted frames. Fault-oriented tests should cover bad CRC/FIFO status, malformed MPDU lengths, statistics size mismatch, RF-kill transitions, missed beacons, and P2P NOA updates.
