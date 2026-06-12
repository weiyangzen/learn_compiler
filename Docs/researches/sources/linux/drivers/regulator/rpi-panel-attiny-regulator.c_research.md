# Research: sources/linux/drivers/regulator/rpi-panel-attiny-regulator.c

## Purpose
This I2C driver controls the Atmel ATTINY microcontroller on the Raspberry Pi 7-inch touchscreen panel. It registers a regulator for panel/bridge power sequencing, a backlight device, and a GPIO chip for reset lines exposed by the microcontroller.

## Important APIs/Data Structures
- `struct attiny_lcd` stores the regmap, mutex, cached port states, GPIO chip, and GPIO state.
- `attiny_regulator` describes the `tc358762-power` regulator with custom enable, disable, and status operations.
- `attiny_bl` provides a backlight `update_status` callback writing `REG_PWM`.
- `mappings[]` maps logical GPIO offsets to ATTINY port registers and masks for bridge and touch reset.
- `attiny_regmap_config` uses an 8-bit regmap with disabled internal locking and maple cache; the driver serializes access with its mutex.

## Control Flow
Probe allocates state, initializes the mutex and regmap, reads `REG_ID` through a custom two-phase I2C read, accepts firmware revisions `0xde` and `0xc3`, clears power and PWM, registers the regulator, registers the backlight, and adds a two-line GPIO chip. Regulator enable performs a sequenced set of ATTINY port writes with sleeps: hold resets, configure orientation, enable main panel power, then release controller state. Disable clears PWM and powers down ports in reverse. GPIO set updates cached port values and performs a bridge register write sequence when bridge reset is released.

## Dependencies
The file depends on I2C, regmap, regulator core, backlight, GPIO, mutex/cleanup guards, and OF matching for `raspberrypi,7inch-touchscreen-panel-regulator`.

## Integration Points
Panel bridge drivers consume `tc358762-power`, reset GPIOs, and the backlight device. The device tree node directly matches this I2C driver. The custom GPIO chip uses sleep-capable operations because all writes go over I2C.

## Risks
The regmap disables internal locking, so every access path must respect `state->lock`; direct future regmap users could race. `attiny_lcd_power_is_enabled()` retries reads but reports enabled based only on `PC_RST_BRIDGE_N`. The bridge reset release sequence embeds magic register writes and delays. Unknown firmware revisions fail probe.

## Test/Build Signals
Build requires I2C, regmap, regulator, GPIO, and backlight support. Runtime signals include successful firmware ID read, regulator registration, backlight registration, GPIO chip creation, correct power-up/down timing on panel hardware, and PWM brightness writes surviving transient I2C failures.
