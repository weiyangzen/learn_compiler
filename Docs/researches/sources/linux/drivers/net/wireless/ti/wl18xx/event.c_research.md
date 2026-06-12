# Research: sources/linux/drivers/net/wireless/ti/wl18xx/event.c

## Purpose
Decodes wl18xx firmware event mailbox vectors and dispatches them into wlcore/mac80211/cfg80211 handlers. It also implements waiting for selected firmware events.

## Important APIs and Data Structures
- `wl18xx_wait_for_event` maps wlcore abstract wait events to wl18xx event bits for peer removal and DFS config completion.
- `wl18xx_process_mailbox_events` reads `struct wl18xx_event_mailbox` from `wl->mbox` and dispatches each set event bit.
- SmartConfig helper functions emit cfg80211 vendor events for sync and decode results.
- Radar and time sync helpers format event-specific data.

## Control Flow
When wlcore observes a mailbox event interrupt, it calls `wl18xx_process_mailbox_events`. The function converts the little-endian event vector, checks each known bit, and calls scan completion, scheduled scan reporting/completion, RSSI trigger, BA constraint, beacon loss, channel switch, dummy packet, max TX failure, inactive station, remain-on-channel completion, SmartConfig vendor events, firmware logger, radar detection, and RX BA window handling.

## Dependencies
- Depends on event IDs from `event.h`, scan completion from `scan.c`, wlcore event helper functions, cfg80211 vendor event APIs, and mac80211 radar/BA APIs.
- Uses mailbox fields with explicit endian conversion for bitmaps and TSF components.

## Integration Points
Installed as `wl18xx_ops.process_mailbox_events` and `wait_for_event` in `main.c`. It connects firmware asynchronous notifications to wlcore state machines and upper mac80211/cfg80211 notifications.

## Risks
- Event mailbox layout and event vector bits are firmware ABI-sensitive.
- SmartConfig vendor event allocation is not NULL-checked before `nla_put`; allocation failure would be hazardous in low-memory paths.
- RX BA window handling assumes `wl->links[link_id].wlvif` and station lookup data are valid for the firmware-provided link.
- Radar debug mode suppresses `ieee80211_radar_detected`, so certification/debug settings can change regulatory behavior.

## Test/Build Signals
- Build validates all wlcore event helper references and vendor attributes.
- Runtime signals include scan completion, scheduled scan events, DFS/radar handling, SmartConfig vendor events, and BA/window/mac80211 notifications.
