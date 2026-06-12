# Research: sources/linux/drivers/leds/leds-max8997.c

## Purpose
This file implements LED class support for MAX8997 flash/movie LEDs. It exposes one LED per platform-device instance and lets user space select operating mode through a custom `mode` sysfs attribute.

## Important APIs/Data Structures
`struct max8997_led` stores the parent `max8997_dev`, LED class device, enable state, LED ID, current LED mode, and a mutex for the mode sysfs path. `max8997_led_set_mode()` programs flash/movie or pin-control bits and adjusts `max_brightness`. `max8997_led_enable()` toggles boost enable. `max8997_led_set_current()` writes flash or movie current registers. `mode_show()` and `mode_store()` expose operating mode.

## Control Flow
Probe allocates one LED, names it from the platform ID, attaches brightness and mode sysfs callbacks, reads optional platform-data defaults for mode and brightness, programs current, initializes the mutex, and registers the LED class device. Brightness writes set current first and then enable or disable boost depending on nonzero brightness. Mode writes parse strings, change register routing, and update maximum brightness under the mutex.

## Dependencies
The driver depends on MAX8997 MFD public/private headers, platform devices, LED class APIs, platform data, and MAX8997 register update helpers over the parent I2C client.

## Integration Points
The parent MAX8997 MFD owns the I2C register access and platform data. User space integrates through LED class brightness and the per-LED `mode` attribute with values `FLASH`, `MOVIE`, `FLASH_PIN_CONTROL`, `MOVIE_PIN_CONTROL`, or `NONE`.

## Risks
Brightness updates are not protected by the same mutex used for mode updates, so concurrent mode and brightness changes can race register programming. Probe uses a stack `name` buffer for `cdev.name`; after probe returns that pointer is invalid, making this a serious lifetime risk. The driver relies on platform-device IDs to distinguish LED0/LED1 and does not validate `pdev->id` against supported range.

## Test/Build Signals
Build signals include MAX8997 MFD definitions and LED class sysfs groups. Runtime signals include correct `mode` sysfs output, max_brightness changing with mode, boost enable toggling, current register writes for flash/movie modes, and no use-after-return symptoms in LED names.
