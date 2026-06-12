# Research: sources/linux/drivers/leds/flash/leds-rt4505.c

## Purpose
This I2C/regmap driver supports the Richtek RT4505 flashlight controller. It exposes torch brightness, flash brightness, strobe, timeout, fault reporting, and optional external-strobe control through LED flash and V4L2 flash interfaces.

## Important APIs/Data Structures
- `struct rt4505_priv` stores device pointer, regmap, mutex, LED flash class device, and V4L2 handle.
- `rt4505_regmap_config` defines an 8-bit register map over reset, config, current, enable, and flags registers.
- LED class callbacks include `rt4505_torch_brightness_set` and `rt4505_torch_brightness_get`.
- Flash ops include `rt4505_flash_brightness_set`, `rt4505_flash_strobe_set`, `rt4505_flash_strobe_get`, `rt4505_flash_timeout_set`, and `rt4505_fault_get`.
- Optional V4L2 operation `rt4505_flash_external_strobe_set` programs external flash mode.

## Control Flow
Probe allocates state, initializes mutex and I2C regmap, resets the chip, gets the first child fwnode, initializes torch/flash/timeout ranges from child properties with defaults and clamps, registers the LED flash class device, initializes V4L2 config, registers a V4L2 flash subdevice, and stores client data. Runtime operations serialize regmap updates under the mutex. Remove releases V4L2 state, and shutdown resets registers so outputs are off.

## Dependencies
The driver depends on `I2C`, OF firmware nodes, `REGMAP_I2C`, LED flash class, mutexes, and optional V4L2 flash LED class. Kconfig selects `REGMAP_I2C` and uses the V4L2 compatibility guard.

## Integration Points
The OF compatible is `richtek,rt4505`. The first child node may provide `led-max-microamp`, `flash-max-microamp`, and `flash-max-timeout-us`; missing values default to hardware minimums with warnings. V4L2 external strobe maps to `RT4505_EXT_FLASH_SET`.

## Risks
Current and timeout limits are clamped but not step-aligned in the property initializer, while register programming uses step-based arithmetic. V4L2 initialization failure aborts probe after the devm LED class registration. Fault mapping reports over-voltage, short, over-temperature, and timeout status from `RT4505_REG_FLAGS`.

## Test/Build Signals
Build with `CONFIG_LEDS_RT4505`. Runtime signals include successful reset write, LED flash class sysfs attributes, torch brightness get/set through `RT4505_REG_ENABLE` and `RT4505_REG_ILED`, V4L2 subdevice creation when enabled, external strobe mode writes, and reset-on-shutdown behavior.
