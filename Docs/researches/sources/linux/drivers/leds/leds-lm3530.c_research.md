# Research: sources/linux/drivers/leds/leds-lm3530.c

## Purpose
`leds-lm3530.c` is an I2C backlight LED driver for the National/TI LM3530. It supports manual I2C brightness, ambient-light-sensor mode, and PWM mode.

## Important APIs/Data Structures
`struct lm3530_data` owns the LED class device, I2C client, platform data, mode, `vin` regulator, cached brightness, and regulator-enabled flag. `struct lm3530_als_data` holds computed ALS register settings. A sysfs `mode` attribute maps `man`, `als`, and `pwm` strings.

## Control Flow
Probe requires platform data and I2C support, initializes the LED class device and regulator, optionally programs registers if an initial brightness is configured, then registers the LED. Register initialization computes general config, ALS windows, ramp settings, and brightness, enables the regulator, and writes the LM3530 register list. Brightness writes either update the I2C brightness register, delegate to platform PWM intensity, or do nothing in ALS mode. Writing `mode` reinitializes the chip and disables PWM output when leaving PWM mode.

## Dependencies
The driver depends on LM3530 platform data, I2C SMBus byte writes, regulator control, optional platform PWM callback, LED sysfs attribute groups, and LED class APIs.

## Integration Points
It binds to I2C ID `lm3530-led` and exposes one LED named `lcd-backlight`. The object is built from `CONFIG_LEDS_LM3530`.

## Risks
The driver is platform-data only and mutates ALS min/max fields when defaults or bounds are applied. `brightness_set` is non-blocking but performs I2C/regulator operations that can sleep, which is a historical API concern. Mode switching relies on valid platform callback behavior for PWM cleanup.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LM3530` maps to `leds-lm3530.o`. Tests should cover missing platform data, each mode path, regulator enable/disable around brightness zero, ALS zone calculation, and sysfs mode parsing/errors.
