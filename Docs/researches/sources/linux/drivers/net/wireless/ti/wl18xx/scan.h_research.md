# Research: sources/linux/drivers/net/wireless/ti/wl18xx/scan.h

## Purpose
Defines the wl18xx scan command ABI and scan operation prototypes.

## Important APIs and Data Structures
- `struct tracking_ch_params` supports tracking-channel payloads with BSSID fields.
- Scan rate enum defines firmware probe request rates: 1 Mbps, 5.5 Mbps, and 6 Mbps.
- `WL18XX_MAX_CHANNELS_5GHZ` sets the wl18xx 5 GHz channel capacity to 32.
- `struct wl18xx_cmd_scan_params` is the unified search/periodic scan command, carrying role, type, thresholds, filters, channel counts/arrays, intervals, SSID, tag, probe rate, and report/termination policy.
- `struct wl18xx_cmd_scan_stop` carries role and scan type for stop operations.
- Declares wl18xx scan and scheduled scan entry points.

## Control Flow
The header is declarative. `scan.c` fills these packed structs and sends them with `CMD_SCAN` or `CMD_STOP_SCAN`.

## Dependencies
- Includes wlcore core, command, and scan headers for command header and channel parameter types.
- Uses mac80211/cfg80211 request types in function prototypes.

## Integration Points
This ABI is consumed by wl18xx scan implementation and firmware. The unified command format lets normal and periodic scan share one payload with different `scan_type` and cycle/report fields.

## Risks
- Packed layout and array capacities must match firmware expectations.
- The anonymous union overlays normal channel arrays and tracking channels; consumers must use the correct view for the selected scan mode.
- Capacity differs from wl12xx, so common code must use `wl->max_channels_5` appropriately.

## Test/Build Signals
- Compile coverage comes from `scan.c` and `main.c` prototypes.
- Runtime validation is firmware accepting scan commands and reporting expected scan events.
