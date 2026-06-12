# Research: sources/linux/drivers/input/keyboard/lkkbd.c

## Purpose
Serio driver for DEC LK201/LK401 keyboards over RS232. It handles keyboard identification, key events, LEDs, bell, and key-click sound commands.

## Important APIs and Data Structures
`struct lkkbd` contains keycode table, ignored ID bytes, input device, serio port, reinit work, name/phys strings, and sound volume settings. `lkkbd_keycode` maps 256 LK scan bytes. Module parameters configure bell, keyclick, ctrlclick, and LK201 Compose behavior.

## Control Flow
`lkkbd_connect()` allocates state/input, opens serio, registers input, and sends a power-cycle reset. Incoming bytes go to `lkkbd_interrupt()`: initial ID bytes are captured, all-keys-up clears all keys, reset byte schedules `lkkbd_reinit()`, known status bytes are ignored, and normal scan bytes toggle the current key state. Input EV_LED and EV_SND callbacks send LK protocol commands. Reinit requests ID, resets defaults, sets LEDs, enables LK401 mode, sets all key divisions to up/down mode, and programs sound.

## Dependencies
Depends on serio RS232 protocol `SERIO_LKKBD`, workqueues, input LED/sound support, and kernel module parameters.

## Integration Points
Registers as a `serio_driver` named `lkkbd`. It exposes `BUS_RS232` input and receives bytes from low-level serio hardware.

## Risks
Normal key bytes toggle based on current input state, so missed bytes can invert state. Reinitialization and byte handling are asynchronous. Device identification affects keymap mutation for Compose behavior.

## Test and Build Signals
Test with serio attach, reset/ID sequence logging, LED and sound event commands, all-keys-up handling, and LK401 extended key enablement.
