# Research: sources/linux/drivers/leds/leds-max77650.c

## Purpose
This file implements LED support for MAX77650/MAX77651 charger/power-supply MFD devices. It registers up to three LEDs and controls per-LED brightness and enable bits in the parent regmap.

## Important APIs/Data Structures
`struct max77650_led` stores the LED class device, parent regmap, and two per-LED register addresses (`regA` and `regB`). `max77650_led_brightness_set()` writes the brightness field and enable bits in register A. Probe allocates an array for three LEDs, parses child `reg` values, registers each LED with extended fwnode naming, initializes register defaults, and enables the LED master bit.

## Control Flow
The platform driver probes under the MAX77650 MFD. It gets the parent regmap, validates the number of child nodes, loops over children, reads `reg`, initializes `regA`/`regB`, registers the LED, writes default values to both LED registers, and finally writes `MAX77650_REG_CNFG_LED_TOP` to enable the LED master. Brightness zero disables the LED; nonzero brightness writes `MAX77650_LED_ENABLE | brightness`.

## Dependencies
The driver depends on the MAX77650 MFD register definitions, platform bus, parent regmap, firmware-node child parsing, and LED class APIs.

## Integration Points
DT compatible `"maxim,max77650-led"` selects this platform driver. Child nodes identify LED indices via `reg`; naming comes from LED fwnodes, with a backwards-compatible default label. The parent MFD owns actual I2C access and regmap lifetime.

## Risks
Child count must be one to three; zero or too many children fail probe. The per-LED array is indexed directly by `reg`, so duplicate `reg` child nodes can overwrite setup state before registration failures surface. Register B is initialized to full duty and is not otherwise exposed by this driver.

## Test/Build Signals
Build signals include MAX77650 MFD header availability. Runtime signals include successful child-node parsing, LED class registration, writes to LED A/B default registers, LED master enable, and visible enable/disable behavior on brightness zero versus nonzero.
