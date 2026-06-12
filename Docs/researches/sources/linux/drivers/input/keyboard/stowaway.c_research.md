# Research: sources/linux/drivers/input/keyboard/stowaway.c

## Purpose

This file implements a serio driver for Stowaway RS232 keyboards. It maps incoming one-byte scancodes to Linux keycodes and reports key press/release events.

## Important APIs/Data Structures

- `skbd_keycode[128]` is the default scancode-to-keycode table.
- `struct skbd` stores the mutable keycode table, input device, serio port, and physical path string.
- `skbd_interrupt()` decodes incoming serial bytes using `SKBD_KEY_MASK` and `SKBD_RELEASE`.
- `skbd_connect()` and `skbd_disconnect()` manage serio/input lifetime.

## Control Flow

The serio core matches RS232 devices with protocol `SERIO_STOWAWAY` and calls `skbd_connect()`. Connect allocates driver and input state, copies the keymap, initializes input identity and key bits, attaches state to the serio port, opens the serio device, and registers the input device. Each received byte is handled immediately: if the masked scancode has a keycode, the driver reports pressed when the release bit is clear and released when it is set, then syncs input. Disconnect closes serio, clears driver data, unregisters input, and frees state.

## Dependencies

The file depends on the serio bus, Linux input core, slab allocation, and the Stowaway serial keyboard byte protocol.

## Integration Points

It registers a serio driver named `stowaway` with `MODULE_DEVICE_TABLE(serio, ...)`. Userspace receives an input device named `Stowaway Keyboard` with `BUS_RS232`, EV_KEY, and EV_REP.

## Risks

Unknown or zero keymap entries are silently ignored. There is no protocol resynchronization beyond single-byte decoding. The keymap is static unless input keycode ioctls mutate the input device's keycode table.

## Test/Build Signals

Signals include serio match/open success, input registration, keybit population excluding zero, and correct press/release behavior for bytes with and without `SKBD_RELEASE`.
