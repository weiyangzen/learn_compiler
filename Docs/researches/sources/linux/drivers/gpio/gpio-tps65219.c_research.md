# Research: sources/linux/drivers/gpio/gpio-tps65219.c

## Purpose
This driver supports GPIO/GPO pins on TI TPS65214, TPS65215, and TPS65219 PMIC family devices. It models one multifunction GPIO0 plus one or two output-only GPOs depending on the chip variant.

## Important APIs/Data Structures
`struct tps65219_gpio` stores a variant-specific `change_dir` function, gpiochip, and parent `struct tps65219`. Separate template chips define the TPS65214 two-line and TPS65219 three-line configurations. Variant direction callbacks read different registers and bit polarity.

## Control Flow
Probe selects the template and direction-change implementation from the platform ID driver data. `get_direction()` reports output for GPO-only lines and reads variant-specific direction state for GPIO0. `set()` maps Linux offset 0 to bit 2 and GPO offsets to bits 0/1 in `TPS65219_REG_GENERAL_CONFIG`. Direction output sets the value first, then attempts direction change only for GPIO0. TPS65219 direction changes are intentionally rejected because the bit is NVM-defined and unsafe to change in Linux; TPS65214 has a writable path after checking the MFP state.

## Dependencies
It depends on TPS65219 MFD definitions, regmap, platform IDs carrying `enum pmic_id`, and gpiolib.

## Integration Points
MFD children named `tps65214-gpio` or `tps65219-gpio` instantiate this driver. Consumers must account for output-only GPO lines and GPIO0's NVM/multifunction limitations.

## Risks
`tps65219_gpio_get()` calls the TPS65219 direction callback even for TPS65214, which appears variant-sensitive and should be reviewed. TPS65219 GPIO0 direction changes always fail by design. GPIO0 status is tied to `MULTI_DEVICE_ENABLE`, not a normal GPIO status bit.

## Test/Build Signals
Build requires the TPS65219 MFD header. Runtime tests should cover TPS65214 and TPS65219 platform IDs separately, GPIO0 input/output behavior, GPO output-only failures, and attempts to change TPS65219 NVM-defined direction.
