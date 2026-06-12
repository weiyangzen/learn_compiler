# Research: sources/linux/drivers/input/keyboard/newtonkbd.c

## Purpose
Serio RS232 driver for Apple Newton keyboards. It decodes one-byte scan events and reports them through the Linux input subsystem.

## Important APIs and Data Structures
`struct nkbd` stores a 128-entry keycode table, input device, serio port, and physical path string. `nkbd_keycode` maps Newton scan values to Linux keycodes. `NKBD_KEY` masks the low 7-bit key index and `NKBD_PRESS` marks press state.

## Control Flow
`nkbd_connect()` allocates state/input, copies the keymap, sets input identity/capabilities, opens the serio port, and registers input. Incoming bytes go to `nkbd_interrupt()`, which ignores unmapped scan codes except for `0xe7`, treats low 7 bits as key index, and reports bit 7 as pressed. Disconnect closes serio, clears driver data, unregisters input, and frees state.

## Dependencies
Depends on serio protocol `SERIO_NEWTON`, input core, and RS232 low-level transport.

## Integration Points
Registers as serio driver `newtonkbd`, exposing a `BUS_RS232` input device named `Newton Keyboard`.

## Risks
No `MSC_SCAN` events are emitted, only key reports. Press state is passed as the raw `0x80` bit rather than normalized boolean, relying on input core truthiness. Unknown bytes are ignored, which is acceptable for init chatter but can hide protocol errors.

## Test and Build Signals
Test with serio attach/open, init sequence end byte logging, mapped key press/release bytes, ignored unmapped bytes, and clean disconnect/unregister behavior.
