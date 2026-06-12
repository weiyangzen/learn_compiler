# Research: sources/linux/drivers/net/wireless/ti/wl12xx/cmd.c

## Purpose
`cmd.c` implements wl12xx chip-specific firmware test/configuration commands for INI/NVS radio parameters and channel switching.

## Important APIs/Data Structures
Exported functions include `wl1271_cmd_general_parms()`, `wl128x_cmd_general_parms()`, `wl1271_cmd_radio_parms()`, `wl128x_cmd_radio_parms()`, `wl1271_cmd_ext_radio_parms()`, and `wl12xx_cmd_channel_switch()`. Payload structures are declared in `cmd.h` and populated from wl1271/wl128x NVS layouts plus `struct wl12xx_priv`.

## Control Flow
General parameter commands validate NVS presence and FEM bounds, copy NVS general params, override reference clocks from platform/private state, optionally request firmware answer for FEM auto-detect, send test command, and store detected FEM manufacturer. Radio commands select the FEM-indexed dynamic parameter block and send band parameters. Channel switch allocates a command, fills role/channel/count/TX stop fields, sends `CMD_CHANNEL_SWITCH`, and frees.

## Dependencies
It depends on wlcore command/debug helpers, local `wl12xx.h`, `cmd.h`, and configuration/NVS structures from `conf.h` and included headers.

## Integration Points
`wl12xx_hw_init()` invokes the parameter commands during boot. `wl12xx_ops.channel_switch` points to `wl12xx_cmd_channel_switch()` for wlcore/mac80211 channel switch requests.

## Risks
NVS layout casts are chip-specific; using wl127x layout for wl128x or vice versa corrupts command payloads. FEM auto-detect changes NVS in memory and `wl->fem_manuf`. Channel switch currently forces post-switch TX enabled.

## Test/Build Signals
Runtime signs include successful `CMD_INI_FILE_GENERAL_PARAM`, radio parameter commands, valid FEM manufacturer logs, and successful channel switch completion events.
