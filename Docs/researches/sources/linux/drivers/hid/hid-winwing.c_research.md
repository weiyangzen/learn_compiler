# Research: sources/linux/drivers/hid/hid-winwing.c

## Purpose
This file implements HID support for WinWing Orion 2 throttle grips. It remaps large button ranges into Linux key codes, registers throttle LEDs, and provides rumble force feedback for grip variants that advertise motors.

## Important APIs/Data Structures
- `struct winwing_led`, `struct winwing_led_info`, and `led_info[]` describe three LED class devices: backlight, `a-a`, and `a-g`.
- `struct winwing_drv_data` stores HID device state, LED output buffer, rumble output buffer, rumble work item, cached rumble magnitudes, variant flag, and flexible LED array.
- `winwing_map_button()` converts HID button numbers into joystick, trigger-happy, macro, or reserved key codes depending on the grip model.
- `winwing_led_write()` and `winwing_init_led()` implement LED class registration and vendor-style output reports.
- `winwing_init_ff()`, `winwing_play_effect()`, and `winwing_haptic_rumble()` implement memless `FF_RUMBLE`.

## Control Flow
Probe parses the HID descriptor, allocates driver data sized for three LEDs, records `driver_data` as the grip-variant flag, initializes rumble work, and starts HID hardware. During HID input configuration, the driver registers LEDs and, for `has_grip15` variants, initializes force feedback. HID input mapping intercepts button usages for joystick applications and maps them to Linux key codes. LED brightness writes send a 14-byte output report under `lights_lock`; rumble effects cache the requested magnitudes and schedule work that sends separate left and right motor output reports when values change.

## Dependencies
- Uses HID, HIDRAW, input force-feedback, LED class, mutex, workqueue, and devm allocation APIs.
- The device table binds specific vendor/product IDs directly rather than through `hid-ids.h`.
- Relies on vendor output report byte sequences inferred from USB traffic and encoded in the driver.

## Integration Points
- Hooks HID `.input_mapping`, `.input_configured`, `.probe`, and `.remove`.
- Exposes LED controls through the kernel LED class with names derived from the input device.
- Exposes rumble through the input force-feedback memless API on supported variants.

## Risks
- Vendor output reports are magic constants; firmware changes could break LED or rumble control without descriptor-level indication.
- Button mapping reserves or remaps ranges differently by `has_grip15`; incorrect `driver_data` would produce confusing user-visible key layouts.
- `winwing_init_ff()` allocates `report_rumble` but does not explicitly check allocation failure before registering FF, leaving later rumble requests to fail with `-EINVAL` if allocation failed.

## Test/Build Signals
- Build signal: compilation requires LED and FF helper APIs plus `struct_size()` support.
- Runtime signal: supported product IDs should expose three LED class devices and a joystick input with mapped buttons.
- Behavioral signal: LED brightness changes should issue 14-byte output reports; rumble effects on TGRIP-15E/TGRIP-15EX should update left and right motors only when magnitudes change.
