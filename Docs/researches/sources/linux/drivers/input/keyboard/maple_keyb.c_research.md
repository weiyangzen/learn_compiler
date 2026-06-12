# Research: sources/linux/drivers/input/keyboard/maple_keyb.c

## Purpose
SEGA Dreamcast Maple bus keyboard driver. It polls Maple keyboard condition data and reports USB-HID-like scancodes through input.

## Important APIs and Data Structures
`struct dc_kbd` holds the input device, 256-entry keycode table, and old/new 8-byte condition reports. `dc_kbd_keycode` maps Maple/HID scancodes to Linux keycodes. A global mutex protects cleanup against asynchronous Maple callbacks.

## Control Flow
Probe allocates state/input, copies keymap, registers input, starts Maple condition polling with `maple_getcond_callback()`, and stores driver data. The callback checks function id, copies the 8-byte report, and calls `dc_scan_kbd()`. Scanning reports modifier bits from byte 0 and compares six key slots in bytes 2-7 against the old report to emit releases and presses. Remove unregisters input under the global mutex.

## Dependencies
Depends on Dreamcast Maple bus APIs, input core, module init/exit registration, and Maple polling cadence.

## Integration Points
Maple driver function `MAPLE_FUNC_KEYBOARD`, driver name `Dreamcast_keyboard`. Input parent is the Maple device, and product name becomes the input name.

## Risks
The press detection appears to check whether the new key existed in the old buffer, which may suppress true new presses. Maple polling is tied to VBLANK and may be low frequency. Callback/removal synchronization depends on `mutex_try`.

## Test and Build Signals
Runtime signals include Maple probe, condition callback delivery, modifier and rollover key reporting, input unregister during remove, and behavior when unknown scancodes appear.
