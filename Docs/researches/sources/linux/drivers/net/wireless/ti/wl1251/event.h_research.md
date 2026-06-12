# Research: sources/linux/drivers/net/wireless/ti/wl1251/event.h

## Purpose
This header defines the WL1251 firmware event mailbox ABI, event bit constants, mailbox data layout, power-save status values, and event helper prototypes.

## Important APIs/Data Structures
- Event bit enum defines scan complete, calibration, roaming/RSSI, PS report, synchronization timeout, health/debug/MAC, join/disconnect/channel-switch, BSS lose/regain, BT PTA, and other mailbox event ids.
- `struct event_debug_report` holds debug event id, parameter count, and three report values.
- `struct event_mailbox` mirrors the firmware mailbox with vector/mask, RSSI/SNR, PS status, scheduled scan status/channels, health/BT counters, debug reports, FCS errors, and padding.
- PS status enum defines enter/exit power-save success/failure values.
- Prototypes expose `wl1251_event_unmask()`, `wl1251_event_mbox_config()`, `wl1251_event_handle()`, and `wl1251_event_wait()`.

## Control Flow
Firmware writes events into one of two mailbox buffers and interrupts the host. The host reads an `event_mailbox`, computes active unmasked bits, handles known events, and ACKs via register write. `wl1251_event_wait()` can poll mailbox vectors for specific bits during synchronous flows.

## Dependencies
The header depends on `wl1251.h` for the core type and Linux bit macros/types. It is implemented by `event.c` and used by boot/interrupt code.

## Integration Points
- `boot.c` sets the desired `wl->event_mask` using event bit constants and configures mailbox pointers.
- `event.c` consumes `struct event_mailbox` and status values to notify mac80211 and power-save code.
- ACX event mask configuration uses these event bits through `wl1251_acx_event_mbox_mask()`.

## Risks
- Mailbox layout is firmware ABI; packing and padding must match target memory exactly.
- Event bits beyond those processed in `event.c` may be enabled by mistake and then ignored.
- The mask convention is inverted in `wl1251_event_unmask()` (`~wl->event_mask`), so callers must understand enabled-vs-masked semantics.

## Test/Build Signals
- Compile checks validate event struct and prototype users.
- Runtime signal is correct event interrupt handling, ACK behavior, and mac80211 notifications for scan, beacon loss, and RSSI thresholds.
- ABI changes require firmware mailbox trace validation.
