# Research: sources/linux/drivers/net/wireless/ti/wlcore/event.h

## Purpose
`event.h` defines the common wlcore firmware event interface: mailbox event bit meanings, wait-event identifiers, power-save event result constants, firmware logger metadata, and prototypes for common event handling functions.

## Important APIs and Data Structures
- Event bit definitions include `RSSI_SNR_TRIGGER_0_EVENT_ID` through `RSSI_SNR_TRIGGER_7_EVENT_ID` and `EVENT_MBOX_ALL_EVENT_ID`.
- `enum wlcore_wait_event` names command-waitable completions: role stop, peer removal, and DFS config completion.
- `EVENT_ENTER_POWER_SAVE_FAIL` and `EVENT_ENTER_POWER_SAVE_SUCCESS` define firmware PS result values.
- `NUM_OF_RSSI_SNR_TRIGGERS` fixes the RSSI/SNR trigger count at 8.
- `struct fw_logger_information` describes firmware logger ring metadata: max size, actual size, drop count, read pointer, and write pointer.
- Prototypes expose event unmasking, mailbox handling, and all common event callbacks implemented in `event.c`.

## Control Flow
This header defines no executable flow. It provides constants and prototypes used by chip-specific event parsers, command wait helpers, and common event handlers. The intended flow is interrupt-to-mailbox read, chip-specific decode, then call into one or more declared common handlers.

## Dependencies
It relies on kernel `BIT()` and endian types via included context, and forward-declares `struct wl1271`. Consumers include common wlcore event handling, command code that waits for events, and chip-specific mailbox parsers.

## Integration Points
`cmd.c` uses `enum wlcore_wait_event` values for peer removal and DFS configuration waits. `event.c` implements the prototypes. Chip-specific wl12xx/wl18xx code uses the event IDs and helpers when decoding firmware mailboxes.

## Risks
Event bit values and logger metadata layout are firmware ABI. Changing them without coordinated firmware/parser changes will break event dispatch or log extraction. The generic event set here is small; chip-specific code must correctly map richer firmware event mailboxes onto these common callbacks.

## Test and Build Signals
Compilation of common and chip-specific event code validates symbol and enum use. Runtime signals include wait-event completions waking command flows, mailbox events being decoded without unknown-bit regressions, and firmware logger metadata producing bounded log reads.
