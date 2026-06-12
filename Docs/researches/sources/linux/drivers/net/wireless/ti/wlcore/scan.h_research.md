# Research: sources/linux/drivers/net/wireless/ti/wlcore/scan.h

## Purpose

`scan.h` declares common wlcore scan entry points and firmware scan data structures. It defines scan states, timeout and option constants, channel parameter layouts, scheduled-scan SSID command layouts, scan filter enums, and helper prototypes shared by core and chip-specific scan code.

## Important APIs and Data Structures

- Public scan functions include `wlcore_scan()`, `wl1271_scan_build_probe_req()`, `wl1271_scan_stm()`, `wl1271_scan_complete_work()`, scheduled scan config/start/result helpers, `wlcore_set_scan_chan_params()`, and `wlcore_scan_sched_scan_ssid_list()`.
- `struct conn_scan_ch_params` is the packed firmware representation for one scan channel with dwell durations, channel number, TX power attenuation, and DFS flags.
- `struct wlcore_scan_channels` groups per-band active/passive channel arrays and counts for scan commands.
- `struct wl1271_cmd_sched_scan_ssid_list` packages up to `SCHED_SCAN_MAX_SSIDS` SSID entries plus role ID.
- Enums describe scan states, SSID filter modes, BSS scan types, SSID visibility, and scan operation types.

## Control Flow

- This header does not execute code. It provides constants and packed command layouts consumed by `scan.c` and chip-specific scan implementations.

## Dependencies

- Includes `wlcore.h` for core driver types and mac80211/cfg80211 types.
- Firmware command layouts depend on `struct wl1271_cmd_header`, endianness annotations, and IEEE80211 SSID length definitions.
- Max channel constants are coupled to firmware limits and `WL1271_MAX_CHANNELS` checks in `main.c`/`scan.c`.

## Integration Points

- `scan.c` implements the common helpers and uses the state/command definitions here.
- `main.c` includes this header for scan completion work and scan callback integration.
- Chip-specific wl12xx/wl18xx scan code uses the probe request, scan state-machine, scheduled scan config/start, and channel parameter helpers declared here.

## Risks

- Packed firmware structures are ABI-sensitive; padding, field order, or max count changes can break command compatibility.
- `MAX_CHANNELS_5GHZ` is intentionally set to a maximum shared value for wl12xx and wl18xx; reducing it can under-size wl18xx channel arrays.
- Scan state constants are shared with state-machine logic outside this file; reordering them would be risky.

## Test and Build Signals

- Build signals include successful compilation of both common and chip-specific scan modules.
- Runtime validation comes from normal scans, scheduled scans, DFS/passive channel handling, hidden SSID scheduled scans, and scan timeout/completion behavior.
