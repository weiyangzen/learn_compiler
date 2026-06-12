# Research: sources/linux/drivers/net/wireless/ti/wlcore/ps.c

## Purpose

`ps.c` implements wlcore power-save helpers for station mode and AP-mode client sleep handling. It translates mac80211/driver power-save state into firmware commands, updates per-vif flags, enables or disables beacon early termination, and notifies mac80211 when AP clients enter or leave power save.

## Important APIs and Data Structures

- `wl1271_ps_set_mode(struct wl1271 *wl, struct wl12xx_vif *wlvif, enum wl1271_cmd_ps_mode mode)` is the main STA-side power-save API.
- `wl12xx_ps_link_start(struct wl1271 *wl, struct wl12xx_vif *wlvif, u8 hlid, bool clean_queues)` marks an AP client link as sleeping in mac80211.
- `wl12xx_ps_link_end(struct wl1271 *wl, struct wl12xx_vif *wlvif, u8 hlid)` marks an AP client link as awake.
- Internal `wl1271_ps_filter_frames()` drains per-link TX queues, reports each queued skb as `IEEE80211_TX_STAT_TX_FILTERED`, adjusts queue counters, and wakes queues through the low-watermark handler.
- State is tracked by `WLVIF_FLAG_IN_PS`, `wlvif->ap.sta_hlid_map`, `wl->ap_ps_map`, `wl->links[hlid]`, and per-queue `tx_queue_count`.

## Control Flow

- Entering `STATION_AUTO_PS_MODE` or `STATION_POWER_SAVE_MODE` programs wake-up conditions with `wl1271_acx_wake_up_conditions()`, sends `wl1271_cmd_ps_mode()` with the dynamic PS timeout, sets `WLVIF_FLAG_IN_PS`, and conditionally enables beacon early termination for 2.4 GHz low basic rates.
- Returning to `STATION_ACTIVE_MODE` conditionally disables beacon early termination, sends the firmware active-mode command, and clears `WLVIF_FLAG_IN_PS`.
- Unsupported modes are rejected with `-EINVAL`.
- AP client sleep starts only for AP BSS vifs, only if the HLID is a known AP station and not already in `ap_ps_map`. The function finds the mac80211 station under RCU, calls `ieee80211_sta_ps_transition_ni(sta, true)`, optionally filters queued frames, then sets the HLID in `wl->ap_ps_map`.
- AP client wake checks `ap_ps_map`, clears the bit, finds the station, and calls `ieee80211_sta_ps_transition_ni(sta, false)`.

## Dependencies

- Firmware command and ACX APIs from `io.h`, `tx.h`, and `acx.h`: `wl1271_cmd_ps_mode()`, `wl1271_acx_wake_up_conditions()`, `wl1271_acx_bet_enable()`, and `wl1271_handle_tx_low_watermark()`.
- mac80211 station lookup and notification: `ieee80211_find_sta()`, `ieee80211_sta_ps_transition_ni()`, and `ieee80211_tx_status_ni()`.
- Shared wlcore state and queue structures from `wlcore.h` and TX helpers.

## Integration Points

- `main.c` calls `wl1271_ps_set_mode()` from STA BSS changes, suspend/resume configuration, and firmware-switch preparation.
- `main.c` calls `wl12xx_ps_link_start()` and `wl12xx_ps_link_end()` from IRQ firmware status processing when AP station firmware PS status and buffered packet counts change.
- TX path counters and per-link queues are shared with `tx.c` and `main.c`; filtering queued frames directly affects mac80211 retry behavior.

## Risks

- `wl1271_ps_filter_frames()` must keep global and per-vif queue counters in sync with drained skbs; mismatches can wedge queue flow control.
- The AP station notification path depends on `ieee80211_find_sta()` succeeding under RCU. Missing station objects leave wlcore maps unchanged on start and only log on end.
- Beacon early termination is rate/band dependent; changing basic-rate handling can produce firmware power-save regressions on 2.4 GHz.
- `WARN_ON(wl12xx_is_dummy_packet())` skips dummy packet status; if a dummy packet reaches these queues, counters may still be decremented.

## Test and Build Signals

- Build requires the `enum wl1271_cmd_ps_mode`, `WLVIF_FLAG_*`, and mac80211 APIs to match declarations in wlcore headers.
- Runtime signals include successful STA dynamic PS entry/exit, firmware wake-up condition programming, AP client sleep/wake transitions visible to mac80211, and TX filtered statuses for sleeping AP clients.
- Stress tests should cover AP clients toggling PS under queued traffic, STA suspend/resume, 2.4 GHz low-rate BET enable/disable, and queue counter recovery after filtering.
