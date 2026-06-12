# Research: sources/linux/drivers/net/wireless/ti/wl12xx/event.h

## Purpose
`event.h` defines wl12xx firmware event bit IDs, the event mailbox ABI layout, and prototypes for event wait and mailbox processing hooks.

## Important APIs/Data Structures
The event enum defines bits from measurement events through scan, role stop, radar, channel switch, BSS loss/regain, retry failure, Soft Gemini, peer removal, periodic scan, BA constraint, and remain-on-channel completion. `struct wl12xx_event_mailbox` is the packed firmware mailbox consumed by `event.c`.

## Control Flow
The header has no runtime flow. It determines which mailbox bits `event.c` can decode and which fields are available for wlcore event forwarding.

## Dependencies
It includes `../wlcore/wlcore.h` for shared wlcore types and constants such as RSSI/SNR trigger count.

## Integration Points
`main.c` builds `wl->event_mask` and `wl->ap_event_mask` from these bits during boot. `event.c` interprets the mailbox and waits on selected event IDs.

## Risks
The event mailbox is firmware ABI-sensitive. Bit definitions use high-order bits, so incorrect signedness or width would break event masking. Adding events requires updating boot masks and processing logic.

## Test/Build Signals
Build validates mailbox field references. Runtime validation includes correct event dispatch for scan, channel switch, ROC, BA constraints, and station inactivity/retry events.
