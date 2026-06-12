# Research: sources/linux/drivers/net/wireless/ti/wl12xx/scan.h

## Purpose
Defines wl12xx firmware command payloads and public scan function prototypes for normal scans and scheduled scans. It is the layout contract between wl12xx scan code and wl1271-class firmware.

## Important APIs and Data Structures
- `WL12XX_MAX_CHANNELS_5GHZ` sets the wl12xx scheduled-scan 5 GHz channel array size.
- `struct basic_scan_params` holds scan flags, role, channel count, probe count, TID trigger, SSID, rate, band, and tag.
- `struct basic_scan_channel_params` describes dwell times, BSSID filters, transmit power, channel, DFS candidate, and activity flags.
- `struct wl1271_cmd_scan` wraps the command header, basic params, up to `WL1271_SCAN_MAX_CHANNELS`, and source MAC.
- `struct wl1271_cmd_sched_scan_config`, `wl1271_cmd_sched_scan_start`, and `wl1271_cmd_sched_scan_stop` define periodic scan command payloads.
- Declares wl12xx scan entry points used by lower-driver ops.

## Control Flow
The header has no executable flow. Its structures are populated in `scan.c`, then passed to firmware through `wl1271_cmd_send` with command IDs such as `CMD_SCAN`, `CMD_CONNECTION_SCAN_CFG`, `CMD_START_PERIODIC_SCAN`, and `CMD_STOP_PERIODIC_SCAN`.

## Dependencies
- Includes wlcore core, command, and scan headers for `struct wl1271`, command headers, channel constants, and scan helper types.
- Uses Linux/mac80211 types such as `cfg80211_scan_request`, `cfg80211_sched_scan_request`, and `ieee80211_scan_ies` through prototypes.

## Integration Points
The packed structs must match the firmware ABI exactly. `wl12xx/scan.c` writes them, wlcore command transport sends them, and firmware interprets fields such as role ID, band, channel arrays, intervals, and scan tags.

## Risks
- Any field reordering, packing change, or size change can break firmware command compatibility.
- 5 GHz channel capacity differs from wl18xx, so copying wl18xx layouts into wl12xx would be unsafe.
- Comments identify firmware-internal fields, which should be preserved even if host code does not use them.

## Test/Build Signals
- Compile-time validation primarily comes from consumers compiling against these prototypes and struct definitions.
- Runtime validation is indirect: successful scan command acceptance and scheduled scan behavior indicate ABI alignment.
