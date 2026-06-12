# Research: sources/linux/drivers/net/wireless/ti/wl18xx/cmd.c

## Purpose
Implements wl18xx-specific firmware command helpers for channel switching, SmartConfig, DFS/CAC, radar debug, and DFS master restart.

## Important APIs and Data Structures
- `wl18xx_cmd_channel_switch` builds `struct wl18xx_cmd_channel_switch` with role, channel, switch timing, stop-TX flag, band, channel type, and supported rates.
- SmartConfig helpers start, stop, and set a 16-byte group key.
- DFS helpers send CAC start/stop, radar detection debug, and DFS master restart commands.
- Uses command payloads declared in `cmd.h` and command IDs from wlcore command definitions.

## Control Flow
Functions allocate payloads, validate inputs where needed, fill role/band/rate fields, send firmware commands via `wl1271_cmd_send`, then free payloads. Channel switch computes local supported rates from global enabled rates, MCS rates, station/AP-specific masks, and P2P CCK restrictions before sending. CAC selects start or stop command based on the `start` boolean.

## Dependencies
- Depends on `wl1271_cmd_send`, wlcore hardware ops for rate masks and channel type conversion, and mac80211 channel-switch definitions.
- Uses `struct wl12xx_vif` role, band, channel, BSS type, P2P flag, and channel type.

## Integration Points
These functions are installed in `wl18xx_ops` for channel switch, SmartConfig, CAC, and DFS restart. Debugfs radar testing calls `wl18xx_cmd_radar_detection_debug`. Event handling waits for DFS and channel switch completion events emitted by firmware.

## Risks
- Incorrect rate mask construction can break channel switch interoperability, especially for P2P and MIMO/wide-channel modes.
- `wl18xx_cmd_smart_config_set_group_key` requires exactly 16 bytes; callers must validate user input before passing it.
- CAC band defaults to 2.4 GHz unless 5 GHz is detected; DFS use should normally be 5 GHz.
- Command payload layouts are firmware ABI-sensitive.

## Test/Build Signals
- Build validates all command payload declarations.
- Runtime signals include command return codes, DFS/channel-switch completion events, radar debug behavior, and SmartConfig vendor events.
