# Research: sources/linux/drivers/net/wireless/silabs/wfx/sta.h

## Purpose
`sta.h` declares WFX mac80211 station/interface callbacks, firmware indication callbacks, and helper reset/PM APIs.

## Important APIs/Data Structures
`struct wfx_sta_priv` stores firmware `link_id` and driver `vif_id` in mac80211 station private data. The header declares all main callbacks implemented in `sta.c`, including interface, AP, IBSS, BSS, station, TIM, AMPDU, channel context, PM, and reset functions.

## Control Flow
`main.c` binds many declarations into `ieee80211_ops`; `hif_rx.c` calls indication handlers; `scan.c` and other files call `wfx_reset()` or `wfx_update_pm()` as coordination helpers.

## Dependencies
It includes mac80211 and forward-declares WFX structures.

## Integration Points
This is the station/AP control-plane API shared across WFX core files.

## Risks
Callback signatures must track mac80211 API changes. `wfx_sta_priv` size is configured in `main.c` and must match the data stored by station add/remove paths.

## Test/Build Signals
Signals include successful mac80211 ops compilation and runtime STA/AP/PM behavior using these callbacks.
