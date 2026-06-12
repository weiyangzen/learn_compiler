# Research: sources/linux/drivers/macintosh/adbhid.c

## Purpose
This driver adapts ADB keyboards, mice, trackpads, special buttons, and related devices to the Linux input subsystem.

## Important APIs/Data Structures
`struct adbhid` stores the input device, ADB address/default ID, handler IDs, mouse kind, keycode table, names, and state flags. `adb_to_linux_keycodes` maps 128 ADB keyboard scancodes to Linux keycodes. Global `keyboard_ids`, `mouse_ids`, and `buttons_ids` record devices found through `adb_register()`. LED update state is managed by `led_request`, `leds_pending`, `pending_devs`, and `leds_lock`.

## Control Flow
Module init probes ADB devices and registers for ADB reset/power notifications. `adbhid_probe()` registers ADB handlers for keyboard, mouse, and misc devices, switches devices to preferred handler IDs where possible, identifies mouse subtypes, initializes special devices, and registers or unregisters Linux input devices to match current bus contents. Packet handlers translate ADB keyboard scancodes, mouse motion/buttons, and power/brightness/audio button packets into input events. Keyboard LED changes from the input core are queued as ADB writes to keyboard LED register 2.

## Dependencies
It depends on the ADB core, Linux input subsystem, optional PowerMac backlight/platform feature helpers, module parameters, notifier chains, ADB request helpers, and spinlock-protected asynchronous LED requests.

## Integration Points
The file registers ADB handlers through `adb_register()` and responds to `ADB_MSG_PRE_RESET`, `ADB_MSG_POWERDOWN`, and `ADB_MSG_POST_RESET`. It creates Linux `input_dev` instances with `BUS_ADB` and supports input LED callbacks for CapsLock/NumLock/ScrollLock.

## Risks
The driver contains many device-specific handler ID probes and initialization sequences, so unusual ADB devices can be misidentified. CapsLock and power/Fn key translation is stateful and sensitive to resume-generated events. LED writes are serialized through a single global ADB request queue. `adbhid_exit()` is empty, so this code effectively relies on built-in or non-unloadable ADB/input lifetime assumptions.

## Test/Build Signals
Build requires `CONFIG_INPUT_ADBHID`. Runtime signals include detected ADB keyboard/mouse log messages, registered input devices, correct key/mouse events, keyboard LED updates, and reprobe after ADB bus reset.
