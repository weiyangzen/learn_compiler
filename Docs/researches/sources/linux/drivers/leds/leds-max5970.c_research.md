# Research: sources/linux/drivers/leds/leds-max5970.c

## Purpose
This file implements LED support for MAX5970/MAX5978 hot-swap controller MFD devices. It exposes each configured LED as a binary LED class device that manipulates bits in the parent controller's LED flash register.

## Important APIs/Data Structures
`struct max5970_led` stores the device, parent regmap, LED class device, and LED index. `max5970_led_set_brightness()` maps `LED_OFF` to setting the indexed disable/flash bit and any nonzero brightness to clearing that bit. `max5970_led_probe()` discovers LED child nodes under the parent `leds` fwnode, validates `reg`, assigns names, and registers class devices.

## Control Flow
Probe gets the parent regmap and the parent `leds` child node. It iterates child LEDs, reads `reg`, skips malformed entries, rejects out-of-range registers with a logged error, allocates state per valid LED, sets binary brightness behavior, and registers the LED. Brightness changes use `regmap_update_bits()` on `MAX5970_REG_LED_FLASH`.

## Dependencies
The driver depends on the MAX5970 MFD header for register and LED-count definitions, a parent regmap, firmware-node APIs, platform devices, and LED class registration.

## Integration Points
It is a platform child of the MAX5970 MFD. LED configuration lives below the parent `leds` fwnode, not necessarily on the platform device itself. User space sees simple max_brightness-one LEDs with `default_trigger` set to `"none"`.

## Risks
The probe return value starts as `-ENODEV` and remains that way if the `leds` node exists but no valid child LED registers are found. The polarity is register-specific: nonzero brightness clears a bit, which can look inverted without datasheet context. Invalid child nodes are partly skipped and partly fatal depending on the error path, so malformed DT may produce partial behavior.

## Test/Build Signals
Build signals include parent MAX5970 MFD definitions and regmap support. Runtime signals include successful discovery of parent `leds` fwnode, registered binary LEDs, and bit updates in `MAX5970_REG_LED_FLASH` when brightness is toggled.
