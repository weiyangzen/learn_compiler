# Research: sources/linux/drivers/video/backlight/gpio_backlight.c

## Purpose
`gpio_backlight.c` implements a simple on/off backlight controlled by a single GPIO. It maps brightness zero to GPIO low and any nonzero brightness to GPIO high.

## Important APIs/Data Structures
`struct gpio_backlight` stores the enable GPIO and default-on state. `gpio_backlight_ops` implement `update_status` and `controls_device`. Probe uses `backlight_properties` with max brightness 1, optional `default-on`, and optional display-device phandle matching.

## Control Flow
Probe obtains the `enable` GPIO with an initial output value based on the `default-on` property, initializes brightness, registers the backlight, and stores driver data. Updates call `backlight_get_brightness()` and set the GPIO to 0 or 1. `controls_device()` resolves the optional `display` phandle so display code can associate the backlight with a panel.

## Dependencies
The driver depends on GPIO descriptors, firmware properties/device tree, OF phandle helpers, platform devices, and the backlight subsystem.

## Integration Points
It binds to `gpio-backlight` compatible nodes or `platform:gpio-backlight`. Device tree can connect it to a display through a `display` property.

## Risks
The brightness model is binary only. Incorrect GPIO polarity in firmware will invert behavior. The `controls_device()` path is OF-specific and returns false if the display phandle is absent or does not match.

## Test/Build Signals
Build requires GPIOLIB and backlight support. Runtime signals are a registered backlight with max brightness 1 and GPIO level changes when writing sysfs brightness.
