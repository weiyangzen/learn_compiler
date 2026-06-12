# Research: sources/linux/drivers/net/wireless/ti/wl12xx/scan.c

## Purpose
Implements wl12xx hardware scan and scheduled scan operations for the wlcore lower-driver ops. It converts cfg80211 scan requests into wl1271 firmware command layouts, advances a band/passive/active scan state machine, builds probe request templates, and stops scan activity through firmware commands.

## Important APIs and Data Structures
- Exports `wl12xx_scan_start`, `wl12xx_scan_stop`, `wl12xx_scan_completed`, `wl12xx_sched_scan_start`, and `wl12xx_scan_sched_scan_stop`.
- `wl1271_get_scan_channels` fills `struct basic_scan_channel_params` from `cfg80211_scan_request`, skips disabled/already-scanned channels, honors band and passive/active filtering, and marks `wl->scan.scanned_ch`.
- `wl1271_scan_send` builds `struct wl1271_cmd_scan` plus `struct wl1271_cmd_trigger_scan_to`, sets role, scan flags, rates, SSID, band, and probe templates.
- Scheduled scan uses `struct wl1271_cmd_sched_scan_config`, `struct wlcore_scan_channels`, and `struct conf_sched_scan_settings`.

## Control Flow
Normal scan starts through `wl12xx_scan_start`, which delegates to `wl1271_scan_stm`. The state machine attempts 2.4 GHz active, 2.4 GHz passive, optionally 5 GHz active, optionally 5 GHz passive, then marks completion by queueing `scan_complete_work`. Each state calls `wl1271_scan_send`; `WL1271_NOTHING_TO_SCAN` moves to the next state, while negative errors force completion work with failure state preserved by the common scan code.

Scheduled scan first calls `wl1271_scan_sched_scan_config`, configures intervals and filters, builds active probe templates per band, sends `CMD_CONNECTION_SCAN_CFG`, then starts with `CMD_START_PERIODIC_SCAN`. Stopping scheduled scan sends `CMD_STOP_PERIODIC_SCAN`; stopping normal scan sends `CMD_STOP_SCAN`.

## Dependencies
- Consumes cfg80211/mac80211 request structures and channel flags.
- Uses wlcore helpers: `wl12xx_cmd_build_probe_req`, `wl1271_cmd_send`, `wlcore_scan_sched_scan_ssid_list`, `wlcore_set_scan_chan_params`, `wlcore_is_p2p_mgmt`, and `wl1271_tx_min_rate_get`.
- Relies on `wl->conf.scan`, `wl->conf.sched_scan`, `wl->scan`, `wl->enable_11a`, and per-vif rate masks/role IDs.

## Integration Points
This file backs the wl12xx scan ops installed by the wl12xx lower driver. Firmware scan completion events re-enter through `wl12xx_scan_completed`, so scan state and common `scan_complete_work` must remain consistent with wlcore event handling. Probe templates are shared with firmware template management and must match the selected role and band.

## Risks
- Recursive state transitions in `wl1271_scan_stm` rely on bounded scan states; invalid state changes could recurse unexpectedly.
- Active scan is skipped when no SSIDs are present, which is correct for broadcast-less active scan but can surprise callers expecting active wildcard scans.
- `req->scan_plans[0]` and first SSID are assumed for scheduled scan, matching current nl80211 constraints in this code but sensitive to API changes.
- Stop allocation failure only logs for scheduled scan stop because the function is void.

## Test/Build Signals
- Build coverage comes from `CONFIG_WL12XX`/wlcore driver compilation and firmware command structure size checks by C type layout.
- Runtime signals include `DEBUG_SCAN` dumps, firmware `CMD_SCAN`/`CMD_STOP_SCAN` return codes, scan completion work execution, and scheduled scan report/completion events.
