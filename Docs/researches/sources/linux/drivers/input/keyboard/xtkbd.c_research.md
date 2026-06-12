# Research: sources/linux/drivers/input/keyboard/xtkbd.c

## Purpose

This file implements a serio input driver for XT keyboards. It decodes XT serial scancodes, ignores extension prefix bytes, and reports key press/release events.

## Important APIs/Data Structures

- `xtkbd_keycode[256]` maps XT scancodes to Linux keycodes.
- `struct xtkbd` stores the mutable keycode table, input device, serio port, and physical path.
- `xtkbd_interrupt()` processes received bytes using `XTKBD_KEY` and `XTKBD_RELEASE`.
- `xtkbd_connect()` and `xtkbd_disconnect()` manage serio and input lifetime.

## Control Flow

The serio core matches `SERIO_XT` and calls connect. Connect allocates state and an input device, copies the keymap, initializes input identity and EV_KEY/EV_REP capability, sets key bits, opens the serio port, and registers input. The interrupt handler ignores `0xe0` and `0xe1` prefix bytes, reports known scancode press/release events, logs unknown keys, and syncs after each event. Disconnect closes serio, clears driver data, unregisters input, and frees state.

## Dependencies

The driver depends on the serio bus, Linux input core, slab allocation, and XT keyboard scancode protocol.

## Integration Points

It registers a serio driver named `xtkbd` and exposes a `BUS_XTKBD` input device named `XT Keyboard`.

## Risks

Extended-prefix handling discards prefix bytes instead of building extended scancodes, limiting key coverage. Unknown scancodes produce warnings. The keybit setup loops to 254, so the final table entry is not used for capability setup.

## Test/Build Signals

Signals include serio open success, input registration, EV_REP availability, ignored prefix bytes, warning logs for unmapped scancodes, and correct press/release reports for mapped XT bytes.
