# Research: sources/linux/drivers/net/wireless/ti/wl18xx/scan.c

## Purpose
Implements wl18xx normal scan and scheduled scan firmware commands. It adapts cfg80211 scan requests into the wl18xx unified scan command format and provides scan stop/completion hooks for wlcore.

## Important APIs and Data Structures
- Exports `wl18xx_scan_start`, `wl18xx_scan_stop`, `wl18xx_scan_completed`, `wl18xx_sched_scan_start`, and `wl18xx_scan_sched_scan_stop`.
- `wl18xx_scan_send` fills `struct wl18xx_cmd_scan_params` for `SCAN_TYPE_SEARCH`.
- `wl18xx_scan_sched_scan_config` fills the same command format for `SCAN_TYPE_PERIODIC`.
- `wl18xx_adjust_channels` copies common `struct wlcore_scan_channels` counts and channel arrays into the wl18xx command.
- `__wl18xx_scan_stop` sends `struct wl18xx_cmd_scan_stop` with search or periodic scan type.

## Control Flow
Normal scan allocates a command, selects the vif role or P2P device role, sets search scan defaults, derives channel lists through `wlcore_set_scan_chan_params`, sets one scan cycle, optionally forces 6 Mbps when `no_cck` is requested, copies the first SSID, builds active probe templates for 2.4 GHz and 5 GHz/DFS bands, then sends `CMD_SCAN`.

Scheduled scan builds the firmware SSID filter list first, configures periodic scan thresholds and filtering, sets short/long interval parameters from config and the first scan plan, builds scheduled probe templates for active bands, and sends `CMD_SCAN`. Stopping uses `CMD_STOP_SCAN` with the matching scan type.

## Dependencies
- Uses wlcore scan helpers, command transport, P2P role helper, and probe template builder.
- Consumes common scan config from `wl->conf.scan` and `wl->conf.sched_scan`, cfg80211 scan requests, and mac80211 scan IEs.

## Integration Points
Installed in `wl18xx_ops` as scan and scheduled-scan callbacks. Firmware scan completion is handled by `event.c`, which calls `wl18xx_scan_completed`; this queues common wlcore scan completion work.

## Risks
- `WARN_ON(req->n_ssids > 1)` documents that only the first SSID is used.
- Normal scan does not check the boolean result of `wlcore_set_scan_chan_params`; empty channel lists may rely on firmware rejection.
- Per-band IEs are marked TODO for normal scan; the code uses request-wide IE data.
- Probe template role IDs must match active scan role selection, especially P2P management.

## Test/Build Signals
- Compile checks ensure command layouts and helper calls are valid.
- Runtime signals include `DEBUG_SCAN` dumps, successful `CMD_SCAN`/`CMD_STOP_SCAN`, scan completion events, and scheduled scan report/completion events.
