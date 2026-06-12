# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/agg.c

## Purpose
This file implements MLD RX A-MPDU aggregation and reorder-buffer management. It creates and tears down firmware BAID sessions, buffers out-of-order QoS frames per RX queue, releases frames based on NSSN/BAR notifications, and handles BA session timeout.

## Important APIs/data structures
Public APIs are `iwl_mld_ampdu_rx_start()`, `iwl_mld_ampdu_rx_stop()`, `iwl_mld_reorder()`, `iwl_mld_handle_frame_release_notif()`, `iwl_mld_handle_bar_frame_release_notif()`, `iwl_mld_del_ba()`, and `iwl_mld_update_sta_baids()`. Core state is `struct iwl_mld_baid_data`, with per-queue `iwl_mld_reorder_buffer` entries and per-sequence skb lists.

## Control flow
Start allocates cacheline-aligned per-queue reorder entries, sends `RX_BAID_ALLOCATION_CONFIG_CMD` add to firmware, stores BAID state under RCU, initializes timers, and maps TID to BAID. RX reorder validates BAID, station mask, TID, QoS data, duplicate/old sequence state, then either passes, drops, or buffers the skb. Release notifications and BAR notifications advance `head_sn` and pass queued skbs to mac80211. Stop removes the BAID from firmware unless restarting, syncs RX queues for DELBA, purges unexpected leftovers, clears RCU mapping, and frees state after RCU.

## Dependencies
The file depends on mac80211 sequence helpers, skb queues, timers, RCU, firmware RX BAID commands, RX descriptors, MLD station/link mappings, and `iwl_mld_send_cmd*()` helpers.

## Integration points
RX handling calls `iwl_mld_reorder()` before handing packets upward. Firmware notification dispatch calls frame release handlers. mac80211 aggregation callbacks call start/stop. Station ID changes use `iwl_mld_update_sta_baids()` to modify firmware mappings.

## Risks
Reorder state is per RX queue and RCU protected, so RX queue sync and RCU freeing are central to safety. A-MSDU subframes require special NSSN handling to avoid releasing a sequence before all subframes arrive. Timer expiry can race with restart/reconfig paths where station pointers are temporarily absent. Firmware BAID/TID/sta mismatches are treated as checks but fall back to pass-through.

## Test/build signals
Signals include successful BAID allocation/removal commands, no WARNs for invalid BAID or station masks, correct delivery ordering under A-MPDU/A-MSDU traffic, BAR-triggered release, DELBA cleanup without leftover skbs, and timeout-triggered `ieee80211_rx_ba_timer_expired()`.
