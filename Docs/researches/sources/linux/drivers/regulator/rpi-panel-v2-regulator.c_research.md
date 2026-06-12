# Research: sources/linux/drivers/regulator/rpi-panel-v2-regulator.c

## Purpose
This I2C driver supports the Raspberry Pi 7-inch touchscreen panel v2 microcontroller. Despite the filename, it exposes the panel reset/power register as GPIO lines and the backlight PWM register as a PWM chip rather than registering a regulator device.

## Important APIs/Data Structures
- `rpi_panel_regmap_config` defines an 8-bit register/8-bit value regmap over three microcontroller registers.
- `rpi_panel_v2_pwm_apply()` implements one PWM channel by writing brightness and enable state into `REG_PWM`.
- `gpio_regmap_config` in probe exposes two bits of `REG_POWERON` as GPIOs for LCD reset and CTP reset.
- `rpi_panel_v2_i2c_shutdown()` forces PWM and power/reset bits off during shutdown.

## Control Flow
Probe allocates one PWM chip, initializes the I2C regmap, stores the regmap as PWM driver data, writes `REG_POWERON` to zero, registers the GPIO regmap, stores client data, and finally adds the PWM chip. PWM `apply` rejects inverted polarity, writes zero when disabled, or writes relative duty encoded in `PWM_BL_MASK` plus `PWM_BL_ENABLE` when enabled.

## Dependencies
The driver depends on I2C, regmap, GPIO regmap, and PWM framework support. It uses OF matching for `raspberrypi,touchscreen-panel-regulator-v2`.

## Integration Points
Consumers use GPIO descriptors for the two reset/control lines and PWM APIs for backlight brightness. The I2C device node is the firmware control point; no regulator core registration occurs in this file.

## Risks
The PWM duty range is limited to five bits, so consumers expecting high-resolution brightness must tolerate quantization. There is no explicit device ID read despite defining `REG_ID`; probe trusts the compatible and I2C accessibility. Shutdown unconditionally clears backlight and power bits, which is appropriate for panel safety but can surprise late consumers.

## Test/Build Signals
Build requires GPIO regmap, PWM, I2C, regmap, and OF support. Runtime validation should confirm PWM registration, two GPIO lines, normal-polarity PWM handling, backlight disable writes zero, and shutdown clears both `REG_PWM` and `REG_POWERON`.
