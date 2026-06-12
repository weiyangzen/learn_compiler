# Research: sources/linux/drivers/leds/leds-lm3642.c

## Purpose
`leds-lm3642.c` drives the TI LM3642 flash LED chip and exposes flash, torch, and indicator LED class devices.

## Important APIs/Data Structures
`struct lm3642_chip_data` contains three LED class devices, cached brightness values, platform pin configuration, regmap, mutex, and last fault flags. Sysfs write-only attributes allow runtime torch and strobe pin enable configuration.

## Control Flow
Probe requires I2C support and LM3642 platform data, allocates state, copies pin settings, initializes regmap and mutex, configures the enable register, and registers flash/torch/indicator LEDs. Brightness callbacks lock with `guard(mutex)`, cache the brightness, and call `lm3642_control()` with the target mode. Control reads fault flags, maps brightness zero to standby, writes current-control bits, folds external pin enables into the opmode value, optionally adds TX pin enable, and updates the enable register. Remove unregisters all LEDs and disables the chip.

## Dependencies
The driver depends on I2C, regmap, LM3642 platform data, LED class devices, cleanup-guard mutex helpers, and sysfs attribute groups.

## Integration Points
It binds to I2C ID `LM3642_NAME` from the platform-data header. Fixed class names are `flash`, `torch`, and `indicator`; flash and torch have default triggers. The object is built from `CONFIG_LEDS_LM3642`.

## Risks
The driver is platform-data only. `torch_pin_store()` and `strobe_pin_store()` derive the chip container through `cdev_indicator`, even though the attributes are attached to torch/flash cdevs, which is a suspicious container mismatch in this file. Manual registration/unregistration requires correct unwind ordering.

## Test/Build Signals
Build signal: `CONFIG_LEDS_LM3642` maps to `leds-lm3642.o`. Tests should cover platform-data absence, flash/torch/indicator mode writes, fault flag reads, sysfs pin attribute container behavior, and remove-time shutdown.
