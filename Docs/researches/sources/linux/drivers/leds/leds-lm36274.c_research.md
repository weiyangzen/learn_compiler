# Research: sources/linux/drivers/leds/leds-lm36274.c

## Purpose
`leds-lm36274.c` provides the LED/backlight child driver for the TI LM36274 LMU family device.

## Important APIs/Data Structures
`struct lm36274` embeds a LED class device and `struct ti_lmu_bank`, plus parent regmap and an array of up to four LED source indices. It delegates brightness writes to `ti_lmu_common_set_brightness()`.

## Control Flow
Probe obtains the parent `struct ti_lmu`, allocates state, parses exactly one firmware child node, reads its `led-sources`, writes the backlight enable register with selected sources plus the backlight-enable bit, initializes the common LMU brightness register descriptors, and registers the LED through `devm_led_classdev_register_ext()`.

## Dependencies
The driver depends on the TI LMU MFD/regmap, the shared `leds-ti-lmu-common` helpers, firmware child-node parsing, and platform-device probing.

## Integration Points
It binds to `ti,lm36274-backlight` as a platform child named `lm36274-leds`. The object is built from `CONFIG_LEDS_LM36274`.

## Risks
The driver requires exactly one child node and at least one valid `led-sources` entry. It puts the fwnode manually on success and failures after parsing, so ownership paths must remain consistent. Brightness behavior depends on the common LMU helper configuration.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LM36274` maps to `leds-lm36274.o`. Tests should cover zero/multiple child-node rejection, source-bit enable calculation, LMU common 11-bit brightness writes, and fwnode cleanup paths.
