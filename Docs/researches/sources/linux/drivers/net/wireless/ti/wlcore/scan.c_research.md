# Research: sources/linux/drivers/net/wireless/ti/wlcore/scan.c

## Purpose

`scan.c` implements common wlcore scan orchestration for one-shot hardware scans and scheduled-scan SSID filtering. It builds firmware channel parameter blocks from cfg80211 requests, tracks scan state, handles scan timeout/completion cleanup, restores connection-monitor templates, and notifies mac80211/cfg80211.

## Important APIs and Data Structures

- `wlcore_scan()` starts a one-shot scan for a vif and cfg80211 scan request.
- `wl1271_scan_complete_work()` is the delayed completion/timeout work item.
- `wlcore_set_scan_chan_params()` fills `struct wlcore_scan_channels` with active, passive, DFS, and passive-active channel groups.
- `wlcore_scan_sched_scan_ssid_list()` builds and sends `struct wl1271_cmd_sched_scan_ssid_list` and returns a firmware scan filter type.
- `wlcore_scan_sched_scan_results()` notifies mac80211 of scheduled scan results.
- Channel parameters are stored in arrays of `struct conn_scan_ch_params`, with counts in `passive[]`, `active[]`, `dfs`, and `passive_active`.

## Control Flow

- `wlcore_scan()` rejects concurrent scans, records requested SSID and request pointer, marks scan state as active, assumes failure until proven otherwise, queues `scan_complete_work` for `WL1271_SCAN_TIMEOUT`, and calls the chip-specific `wl->ops->scan_start()`.
- `wl1271_scan_complete_work()` locks the driver, ignores stale/off states, idles scan state, clears scanned-channel state and request pointers, wakes the device, rebuilds AP probe request templates for associated STA vifs, queues recovery if `wl->scan.failed` remained true, refreshes regulatory config, autosuspends, and calls `ieee80211_scan_completed()`.
- `wlcore_set_scan_chan_params()` calls `wlcore_scan_get_channels()` across 2.4 GHz passive/active, 5 GHz passive/DFS/active, and clears unsupported 802.11j bands. It returns whether any channel was selected.
- `wlcore_scan_get_channels()` filters requested cfg80211 channels by band, disabled/radar/no-IR/passive state, computes dwell times from normal scan or scheduled scan configuration, converts microseconds to milliseconds, and fills firmware channel parameter entries.
- `wlcore_scan_sched_scan_ssid_list()` classifies scheduled scan SSID behavior into any, disabled, or list filtering; it validates hidden SSID requests against match sets, sends `CMD_CONNECTION_SCAN_SSID_CFG`, and frees the temporary command.

## Dependencies

- mac80211/cfg80211 scan APIs: `cfg80211_scan_request`, `cfg80211_sched_scan_request`, channel flags, scan completion, and scheduled scan results.
- Runtime PM for safe command access during completion.
- Local firmware command helpers: `wl1271_cmd_send()`, `wl1271_cmd_build_ap_probe_req()`, `wlcore_cmd_regdomain_config_locked()`, and chip-specific scan ops.
- wlcore configuration structures: `conf.scan`, `conf.sched_scan`, and scan state in `wl->scan`.

## Integration Points

- `main.c` calls `wlcore_scan()` from `.hw_scan`, scan stop from `.cancel_hw_scan`, and scheduled-scan chip ops from `.sched_scan_start/stop`.
- Chip-specific wl12xx/wl18xx scan implementations consume `wlcore_set_scan_chan_params()` and `wlcore_scan_sched_scan_ssid_list()`; both are exported.
- Regulatory channel updates are refreshed after scan completion through `wlcore_cmd_regdomain_config_locked()`.

## Risks

- Scan completion assumes a single active scan and clears global `wl->scan_wlvif`; concurrent scan handling relies on earlier `-EBUSY`.
- `wl->scan.failed` starts true and must be cleared by chip-specific scan/event code; otherwise normal completion schedules recovery.
- Dwell time conversion uses `DIV_ROUND_UP(..., 1000)` and depends on configuration units being microseconds.
- Hidden SSID scheduled scans with match sets require SSID list entries to appear in filters; mismatches return `-EINVAL`.
- Passive-active channels 12-14 are treated like DFS in a special count-from-end scheme, which is easy to disturb.

## Test and Build Signals

- Build signals include exported scan helpers resolving for chip-specific modules and `struct wlcore_scan_channels` layout matching firmware command builders.
- Runtime signals include successful one-shot active/passive scans, scan cancel with `aborted=true`, timeout-triggered recovery on stuck scans, scheduled scan result notifications, and correct channel selection under DFS/no-IR regulatory flags.
