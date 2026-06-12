# Research: sources/linux/drivers/leds/leds-tlc591xx.c

## Purpose
This I2C/regmap driver supports TI TLC59108 and TLC59116 LED controllers, registering DT child outputs as LED class devices with per-channel PWM brightness.

## Important APIs/Data Structures
`struct tlc591xx_led` stores active state, LED number, class device, and private pointer. `struct tlc591xx_priv` holds the fixed LED array, regmap, and LEDOUT register offset. `struct tlc591xx` captures chip variant limits. Helpers configure mode registers, LEDOUT selector bits, and PWM registers.

## Control Flow
`tlc591xx_probe()` validates OF and match data, checks child count against variant max LEDs, initializes regmap, sets MODE1/MODE2 to normal dimming mode, then registers each valid child by `reg`. Brightness zero selects LEDOUT off, brightness equal to max selects LEDOUT on, and intermediate brightness selects dimming mode and writes the PWM register.

## Dependencies
The driver depends on I2C, regmap, OF child parsing, and LED class. It matches `ti,tlc59116` and `ti,tlc59108`.

## Integration Points
DT child nodes select output channels with `reg`; LED core firmware parsing provides names. The regmap abstracts I2C byte access to controller registers.

## Risks
`TLC591XX_MAX_BRIGHTNESS` is 256, while PWM register writes are 8-bit; brightness 256 is treated as full-on instead of written to PWM. There is no duplicate channel reuse beyond a simple active check. Probe requires OF and does not support legacy platform data.

## Test/Build Signals
Build with I2C/regmap and LED class. Runtime tests should cover both variants, invalid/duplicate `reg`, child count limits, brightness zero/full/intermediate paths, and mode register initialization.
