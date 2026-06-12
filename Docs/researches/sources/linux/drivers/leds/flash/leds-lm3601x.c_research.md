# Research: sources/linux/drivers/leds/flash/leds-lm3601x.c

## Purpose
This I2C/regmap driver supports TI LM36010 and LM36011 flash lighting devices. It exposes either infrared or torch/flash operation through one LED flash class device.

## Important APIs/Data Structures
- `struct lm3601x_led` stores the I2C client, regmap, mutex, LED flash class device, LED mode, current limits, timeout, and fault state.
- `enum lm3601x_type` distinguishes supported chip ids.
- `lm3601x_regmap` defines an 8-bit register map with volatile flags/status registers.
- Flash callbacks are `lm3601x_flash_brightness_set`, `lm3601x_strobe_set`, `lm3601x_strobe_get`, `lm3601x_flash_timeout_set`, and `lm3601x_flash_fault_get`.
- `lm3601x_brightness_set` controls torch brightness through the LED class.

## Control Flow
Probe allocates state, parses the first child node for `reg`, torch current, flash current, and flash timeout, initializes the I2C regmap, requests a software reset, initializes the mutex, and registers the LED flash class device. Registration sets flash brightness and timeout ranges and chooses a default label based on whether the child `reg` selects IR or torch mode. Remove puts the chip into standby.

## Dependencies
The driver depends on `I2C`, `LEDS_CLASS`, LED flash class headers, `REGMAP_I2C`, firmware child nodes, and mutexes. Kconfig selects `REGMAP_I2C`.

## Integration Points
OF compatibles are `ti,lm36010` and `ti,lm36011`; I2C IDs are `LM36010` and `LM36011`. The child node uses `reg` to choose `LM3601X_LED_IR` or `LM3601X_LED_TORCH`, plus `led-max-microamp`, `flash-max-microamp`, and `flash-max-timeout-us`.

## Risks
`lm3601x_parse_node` puts the child fwnode before returning it through the output pointer, so fwnode lifetime expectations should be reviewed if modifying this path. Timeout and current conversion use fixed register divisors and must stay aligned with hardware limits. The probe maps any parse failure to `-ENODEV`, which can hide the precise parse error.

## Test/Build Signals
Build with `CONFIG_LEDS_LM3601X`. Runtime signals include reset register write, LED flash class device creation with `torch` or `infrared` default label, standby write during remove, flash current/timeout sysfs operations updating regmap fields, and fault reads from `LM3601X_FLAGS_REG`.
