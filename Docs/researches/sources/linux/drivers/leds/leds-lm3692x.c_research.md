# Research: sources/linux/drivers/leds/leds-lm3692x.c

## Purpose
`leds-lm3692x.c` drives TI LM36922/LM36923 backlight LED devices with optional enable GPIO, optional VLED regulator, fault checking, and LED sync selection.

## Important APIs/Data Structures
`struct lm3692x_led` holds mutex, I2C client, LED class device, regmap, optional enable GPIO/regulator, selected LED enable mode, model ID, cached boost/brightness control bytes, and enabled state. `lm3692x_regmap_config` provides cached defaults.

## Control Flow
Probe allocates state, initializes regmap and mutex, parses firmware, registers the LED, and enables the device. Firmware parsing gets optional enable GPIO/regulator, validates OVP property into `boost_ctrl`, reads the first child `reg` as LED sync selection, optionally converts `led-max-microamp` to max brightness, and registers the LED. Enabling powers regulator/GPIO, clears faults, writes a safe initialization sequence with LEDs disabled and brightness zero, configures boost/PWM registers, and enables requested LED strings. Brightness zero disables; nonzero ensures enable, checks faults, and writes MSB/LSB brightness.

## Dependencies
The file depends on I2C, regmap, optional GPIO/regulator frameworks, firmware properties, LED class registration, and mutex locking.

## Integration Points
It binds to `ti,lm36922` and `ti,lm36923` compatibles and matching I2C IDs. The first child node defines LED naming and sync selection. The object is built from `CONFIG_LEDS_LM3692X`.

## Risks
`lm3692x_brightness_set()` ignores the return value from `lm3692x_leds_enable()` before fault and brightness writes, so an enable failure can be followed by register access. LED3 is only valid on LM36923. Fault registers are read twice because the first read may clear faults.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LM3692X` maps to `leds-lm3692x.o`. Tests should cover both models, OVP validation, regulator/GPIO failures, LED3 rejection on LM36922, fault flag behavior, and 11-bit brightness split into MSB/LSB writes.
