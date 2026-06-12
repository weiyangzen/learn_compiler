# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/sta.c

## Purpose

This file manages DVM firmware station table state. It prepares, adds, removes, deactivates, restores, and updates stations; initializes default link-quality commands for local/broadcast stations; manages static WEP and dynamic per-station keys; and sends station modifications for HT flags, aggregation, TID enablement, and power-save TX counts.

## Important APIs and Data Structures

- `iwl_send_add_sta()`: sends `REPLY_ADD_STA` synchronously or asynchronously and activates driver station state on success.
- `iwl_add_station_common()` and `iwl_prep_station()`: allocate a station ID, initialize `struct iwl_addsta_cmd`, and send it to firmware.
- `iwl_remove_station()` and `iwl_deactivate_station()`: remove or locally deactivate station state.
- `iwl_clear_ucode_stations()` and `iwl_restore_stations()`: reconcile driver-known stations after firmware station table clearing events such as unassociated RXON.
- `iwl_send_lq_cmd()`: validates and sends `REPLY_TX_LINK_QUALITY_CMD`.
- `iwlagn_add_bssid_station()`, `iwlagn_alloc_bcast_station()`, `iwl_update_bcast_station()`, and `iwl_update_bcast_stations()`: local and broadcast station support.
- `iwl_set_default_wep_key()`, `iwl_remove_default_wep_key()`, `iwl_restore_default_wep_keys()`: static WEP table management.
- `iwl_set_dynamic_key()`, `iwl_remove_dynamic_key()`, `iwl_update_tkip_key()`: dynamic key-cache and station-key mapping management.
- `iwl_sta_rx_agg_start()`, `iwl_sta_rx_agg_stop()`, `iwl_sta_tx_modify_enable_tid()`: station modification helpers for aggregation/TID state.

Key state includes `priv->stations[]`, `priv->num_stations`, `priv->sta_lock`, `priv->tid_data[][]`, `priv->ucode_key_table`, context station IDs, and per-context WEP key arrays.

## Control Flow

Station addition begins with `iwl_add_station_common()`. Under `sta_lock`, it calls `iwl_prep_station()` to select a station ID: AP station ID for AP/BSSID, broadcast station ID for broadcast address, or the first matching/free dynamic slot. It prevents duplicate in-progress adds, initializes the cached `iwl_addsta_cmd`, records context ID, sets HT flags, marks firmware add in progress, then sends the command outside the spinlock. Synchronous `iwl_send_add_sta()` requests a response skb and, on success, marks the station `IWL_STA_UCODE_ACTIVE`.

Station removal checks readiness and station state, clears local LQ data for local stations, zeroes per-TID data, clears driver-active state, decrements station count, and sends `REPLY_REMOVE_STA`. On firmware success it clears ucode-active state and zeroes the station entry unless the removal is temporary.

RXON transitions can clear firmware station state without explicit remove commands. `iwl_clear_ucode_stations()` clears driver ucode-active bits by context. `iwl_restore_stations()` finds driver-active stations missing from firmware, marks them in progress, resends add-station commands, and restores saved LQ commands when available.

Link-quality setup uses `iwl_sta_fill_lq()` to build a conservative retry table starting at 6M or 1M depending on band/P2P context, with antenna masks and aggregation defaults. `iwl_send_lq_cmd()` verifies station activity and rejects HT LQ tables on non-HT contexts before sending. During initialization, it also clears the station add-in-progress bit.

Static WEP commands write all four context WEP slots with valid or invalid offsets. Dynamic keys allocate a firmware key-cache offset, identify the station ID, prepare cipher-specific key flags/data in a station modify command, and send it through `REPLY_ADD_STA` with `STA_MODIFY_KEY_MASK`. TKIP update cancels scan before sending a refreshed phase-1 key asynchronously.

Aggregation helpers send station modify commands to add/delete immediate BA TIDs or re-enable TX for a TID. Power-save TX count modification is sent asynchronously.

## Dependencies

This file depends on mac80211 station/VIF/key APIs, Linux ether helpers, DVM transport command sending, firmware station/key command layouts, RXON context state, rate metadata from `rs.h`, and station-private storage used by rate scaling. It also relies on `priv->mutex` for many sleeping command paths and `priv->sta_lock` for station-table mutation.

## Integration Points

- `rx.c` registers `iwl_add_sta_callback()` for async add-station replies.
- `rxon.c` calls station clear/restore, broadcast station update, and WEP restore around RXON commits.
- `rs.c` initializes per-station rate scaling and uses `iwl_send_lq_cmd()` to program firmware LQ tables.
- mac80211 key configuration flows call default/dynamic key helpers.
- Aggregation setup integrates with mac80211 BA state and firmware station modify commands.
- Scan handling is indirectly involved because TKIP key updates call `iwl_scan_cancel()`.

## Risks

- Station state is split between driver-active, ucode-active, local, broadcast, and in-progress bits. Incorrect transitions can leak station IDs or send duplicate firmware adds.
- Some operations drop `sta_lock` to send sleeping firmware commands and then reacquire it. Concurrent changes must respect the in-progress bits.
- RXON can clear firmware station/key tables, so failing to restore stations or WEP keys after disconnect RXON breaks connectivity.
- Dynamic key offset accounting must stay synchronized with firmware; failed commands must roll back `key_mapping_keys` and `ucode_key_table`.
- `iwl_update_tkip_key()` tolerates scan-cancel failure by relying briefly on software decryption, which is a deliberate but security-sensitive fallback.
- Broadcast/local station LQ allocations can fail after station state has been prepared, leaving partially initialized state if callers do not recover.

## Test and Build Signals

Build signals include valid firmware station command structures, key cipher constants, mac80211 station private layout, and lockdep assertions. Runtime signals include successful add/remove station replies, correct station count, no duplicate in-progress station adds, restored stations after RXON changes, valid LQ command sends, working WEP/CCMP/TKIP key install/remove, and BA start/stop station modifications. Edge tests should cover RF-kill removal, firmware not ready, key table exhaustion, invalid station IDs, non-HT context with stale HT LQ table, broadcast station allocation, IBSS BSSID station, and TKIP phase-1 updates during scans.
