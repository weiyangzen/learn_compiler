# Research: sources/linux/drivers/hid/hid-appletb-kbd.c

## Purpose

`hid-appletb-kbd.c` drives the Apple Touch Bar display HID interface used on T2-era MacBook Pro systems. It switches the Touch Bar between escape-only, function-key, special/media-key, and off modes, translates Touch Bar function-key positions into Linux media keys when special mode is active, follows Fn key presses from the internal keyboard, and optionally dims or turns off the Touch Bar backlight after inactivity.

## Important APIs/Data Structures

- `struct appletb_kbd` is the per-device state: the HID output `mode_field`, an input handler plus keyboard/trackpad handles, a referenced `backlight_device`, delayed/work items for dimming and restoration, and saved/current mode state.
- Module parameters `mode`, `fntoggle`, `autodim`, `dim_timeout`, and `idle_timeout` configure default mode, Fn-driven mode toggling, and backlight inactivity behavior.
- `appletb_kbd_keymap` maps Touch Bar scancodes from `KEY_ESC` and `KEY_F1` through `KEY_F12` to escape and media/brightness/keyboard-light keycodes via sparse keymap.
- `mode` sysfs attribute exposes `current_mode` and lets users select a valid mode with `appletb_kbd_set_mode()`.

## Control Flow

Probe parses the HID descriptor, finds the output field for `HID_GD_KEYBOARD` plus `HID_USAGE_MODE`, allocates `struct appletb_kbd`, starts and opens the HID hardware, optionally acquires `appletb_backlight`, registers an input handler for Apple internal keyboard and trackpad devices, sets the default mode, and stores driver data. HID input configuration clears generic keyboard capabilities and installs the sparse keymap. HID events are filtered to Touch Bar slots only; in special mode they are remapped to the sparse-keymap target, and in off mode they are consumed. Input-handler events from the internal keyboard/trackpad reset inactivity timers, and Fn key presses temporarily swap between special and function-key modes. Remove and suspend switch the Touch Bar off; resume restores the saved mode.

## Dependencies

The driver depends on Linux HID core helpers (`hid_parse`, `hid_find_field`, `hid_hw_start`, `hid_hw_open`, `hid_set_field`, `hid_hw_request`), the input handler API, sparse keymap support, USB device matching, workqueues, sysfs device groups, and the backlight subsystem. It declares a soft dependency on `hid_appletb_bl` because the backlight device is expected to exist before keyboard mode management starts.

## Integration Points

It binds only to `USB_VENDOR_ID_APPLE` plus `USB_DEVICE_ID_APPLE_TOUCHBAR_DISPLAY`. It creates `/sys/.../mode` through the HID driver's device groups. It consumes events from the Touch Bar HID input, listens to separate Apple internal keyboard and trackpad input devices, and manipulates the `appletb_backlight` device by name. It also participates in HID power management with `suspend`, `resume`, and `reset_resume`.

## Risks

The backlight lookup is by global name and is optional after an error message, so behavior changes if the companion backlight driver is renamed or late-loaded. Fn toggling calls into HID report I/O from input-event context, making mode state sensitive to error paths and rapid key transitions. Inactivity state is updated without a private lock, relying on workqueue and event ordering being benign. Product-name matching for internal Apple devices is intentionally broad and could match unexpected Apple USB devices if their names include "Internal Keyboard".

## Test/Build Signals

The file is a self-contained HID module via `module_hid_driver(appletb_kbd_hid_driver)` and exports a HID device table. Build coverage should compile HID, USB, input sparse-keymap, backlight, and workqueue paths. Runtime signals include successful probe messages, presence of the `mode` sysfs attribute, Touch Bar mode changes through `hid_hw_request`, correct Fn temporary toggling, media-key translation in special mode, dim/off/restoration timing, and suspend/resume mode restoration.
