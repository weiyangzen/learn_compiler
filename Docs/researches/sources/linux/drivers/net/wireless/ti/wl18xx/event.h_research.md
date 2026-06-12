# Research: sources/linux/drivers/net/wireless/ti/wl18xx/event.h

## Purpose
Defines wl18xx firmware event bit assignments, radar type values, event mailbox layout, and event handling prototypes.

## Important APIs and Data Structures
- Event bit constants cover scan complete, radar, channel switch, BSS loss, max TX failure, dummy packet, inactive STA, peer removal, periodic scan events, BA constraints, remain-on-channel, DFS config, SmartConfig, time sync, firmware logger, and RX BA window changes.
- `enum wl18xx_radar_types` maps firmware radar classifications.
- `struct wl18xx_event_mailbox` is the packed mailbox payload read from firmware, including event vector, result counts, role/link bitmaps, SmartConfig data, TSF parts, and radar data.
- Declares `wl18xx_wait_for_event` and `wl18xx_process_mailbox_events`.

## Control Flow
The header is declarative. Runtime event control flow is implemented in `event.c`, which tests `events_vector` bits and consumes the associated mailbox fields.

## Dependencies
- Includes wlcore core definitions for driver state and constants such as RSSI/SNR trigger counts.
- Uses Linux bit macros and endian integer types.

## Integration Points
The mailbox size is passed to `wlcore_alloc_hw` in `main.c`, and `event.c` casts `wl->mbox` to this layout. Boot code configures event masks that include these event IDs.

## Risks
- Any mismatch between this struct and firmware mailbox layout misroutes asynchronous events.
- SmartConfig arrays are fixed-size; event processing must honor provided lengths to avoid leaking stale bytes.
- Event bit additions require updates in boot event masks and processing dispatch.

## Test/Build Signals
- Compile signals include event handler and main module allocation.
- Runtime validation is correct response to firmware events and absence of spurious/missed mailbox events.
