# Research: sources/linux/drivers/leds/rgb/leds-group-multicolor.c

## Purpose
This platform driver groups existing monochrome LED class devices into one multicolor LED class device, keeping channel updates consistent and exposing a single multicolor sysfs interface.

## Important APIs/Data Structures
`struct leds_multicolor` contains a `led_classdev_mc` and an array of pointers to referenced monochrome `led_classdev`s. The driver uses `devm_of_led_get_optional()`, `led_set_brightness()`, `led_sysfs_disable()`, and `led_sysfs_enable()`.

## Control Flow
Probe repeatedly obtains referenced LEDs by index until no more are available, grows the monochrome pointer array, computes maximum brightness and common suspend flags, allocates subled descriptors, and registers the multicolor LED. `leds_gmc_set()` scales group brightness and per-channel intensity into each monochrome LED's own max brightness. After registering, probe disables write access to individual LED sysfs entries and registers devm actions to restore access on teardown.

## Dependencies
The driver depends on OF LED references, LED class, LED multicolor class, platform devices, and math helpers.

## Integration Points
Firmware references existing LEDs. The grouped LED is registered against the grouping node while individual LEDs remain present but write-disabled to avoid inconsistent user changes.

## Risks
The driver does not explicitly reject zero referenced LEDs before allocating subleds and registering. It depends on internal LED sysfs access controls, so LED core changes can affect behavior. Intensity defaults to the group max brightness rather than per-color calibrated defaults.

## Test/Build Signals
Build with `LEDS_GROUP_MULTICOLOR` and OF LED support. Runtime tests should cover grouping two or more LEDs with different max brightness values, sysfs write disabling/restoration, suspend flag propagation, and brightness scaling math.
