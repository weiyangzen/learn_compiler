# Research: sources/linux/drivers/net/wireless/ti/wl12xx/event.c

## Purpose
`event.c` translates wl12xx firmware mailbox event bits into wlcore event handling calls and implements waits for selected firmware completion events.

## Important APIs/Data Structures
Public APIs are `wl12xx_wait_for_event()` and `wl12xx_process_mailbox_events()`. It interprets `struct wl12xx_event_mailbox`, especially `events_vector`, `events_mask`, scan status, RSSI/SNR metric, BA constraint fields, channel switch status, station aging, and retry bitmaps.

## Control Flow
`wl12xx_wait_for_event()` maps generic wlcore wait events to local firmware event IDs and calls `wlcore_cmd_wait_for_event_or_timeout()`, returning success for unimplemented waits. `wl12xx_process_mailbox_events()` masks event bits, logs the vector, and dispatches scan complete/report, scheduled scan complete, Soft Gemini, beacon loss, RSSI trigger, BA constraint, channel switch, dummy packet, max TX retry, inactive station, and remain-on-channel completion.

## Dependencies
It depends on local `event.h`, `scan.h`, wlcore command/debug, and wlcore event helper functions.

## Integration Points
`main.c` assigns these functions into `wl12xx_ops`. Firmware event masks are configured during boot, and wlcore calls this processor after mailbox interrupts.

## Risks
Unhandled events are silently ignored unless wlcore handles them elsewhere. `0xff` is used as a broad role/link identifier for some events, which may lose precision. Event-mask mismatches can prevent this function from seeing expected bits.

## Test/Build Signals
Runtime signals include completed scans, sched-scan notifications, channel switch completion, RSSI trigger delivery, beacon loss handling, and no stuck waits for role/peer removal completion.
