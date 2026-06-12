# Research: sources/linux/drivers/net/wireless/ti/wl18xx/cmd.h

## Purpose
Declares wl18xx-specific firmware command payloads and helper functions for channel switch, SmartConfig, DFS CAC, radar debug, and DFS master restart.

## Important APIs and Data Structures
- `struct wl18xx_cmd_channel_switch` carries role, new channel, switch time, stop-TX control, supported rates, channel type, and band.
- `struct wl18xx_cmd_smart_config_start` and `struct wl18xx_cmd_smart_config_set_group_key` carry SmartConfig group selection and key data.
- `struct wl18xx_cmd_dfs_radar_debug`, `struct wl18xx_cmd_dfs_master_restart`, and `struct wlcore_cmd_cac_start` define DFS-related payloads.
- Prototypes expose the command helpers implemented in `cmd.c`.

## Control Flow
This header is declarative. Runtime flow is in `cmd.c`, which allocates these packed payloads and submits them through wlcore command transport.

## Dependencies
- Includes wlcore core and ACX headers for `struct wl1271`, `struct wl12xx_vif`, command headers, and shared constants.
- Depends on mac80211 channel switch types through prototypes.

## Integration Points
The payloads are consumed by `wl18xx_ops` callbacks and debugfs/testing paths. Firmware completion is observed through event mailbox handling for channel switch and DFS events.

## Risks
- Packed payload changes can break firmware command ABI.
- `wlcore_cmd_cac_start` is used for both CAC start and stop; field compatibility with both commands must be preserved.
- Function prototype changes must stay synchronized with wlcore ops table signatures.

## Test/Build Signals
- Compile coverage comes from `cmd.c`, `main.c`, and `debugfs.c` includes.
- Runtime validation is command acceptance and expected DFS/channel/SmartConfig events.
