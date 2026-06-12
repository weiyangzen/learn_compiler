# Research: sources/linux/drivers/leds/led-class-multicolor.c

## Purpose
This file implements the multicolor LED class wrapper. It lets a logical LED expose multiple color channels while still registering as a standard LED class device.

## Important APIs/Data Structures
The central type is `struct led_classdev_mc`, which embeds `struct led_classdev` and an array of sub-LED descriptors. Public APIs include `led_mc_calc_color_components()`, `led_classdev_multicolor_register_ext()`, `led_classdev_multicolor_unregister()`, and devres-managed equivalents. Sysfs attributes are `multi_intensity` and `multi_index`.

## Control Flow
`multi_intensity_store()` parses one intensity value per sub-LED, verifies the count, stores intensities, and reapplies current brightness through `led_set_brightness()`. `multi_intensity_show()` and `multi_index_show()` serialize configured values. Registration marks the base LED with `LED_MULTI_COLOR`, attaches the multicolor attribute groups, and calls the base LED registration function.

## Dependencies
It depends on `linux/led-class-multicolor.h`, the LED core, sysfs attributes, `uaccess`, math helpers for `DIV_ROUND_CLOSEST`, and devres for managed lifetime.

## Integration Points
Multicolor-capable drivers register this wrapper instead of a plain LED class device. Triggers can use `led_mc_trigger_event()` from `led-triggers.c`, which calls into the LED core multicolor brightness path.

## Risks
The sysfs parser requires exactly the expected number of intensity entries, so ABI changes would be visible to user space. Intensity-to-brightness calculation depends on `max_brightness`; a zero or stale max would distort channel values. Drivers must keep sub-LED ordering stable because `multi_index` exposes it.

## Test/Build Signals
Build validation is compilation with multicolor LED class enabled. Runtime signals are correct sysfs group creation, rejection of malformed intensity lists, stable color index output, and visible per-channel brightness changes when logical brightness changes.
