# Research: sources/linux/drivers/leds/flash/Kconfig

## Purpose
This Kconfig file defines flash and torch LED driver options under the LED flash class. It includes GPIO/protocol controllers, I2C controllers, and PMIC/MFD-hosted flash blocks, with optional V4L2 flash LED class integration expressed through dependency logic.

## Important APIs/Data Structures
- The entire file is gated by `if LEDS_CLASS_FLASH`.
- Driver symbols include `LEDS_AAT1290`, `LEDS_AS3645A`, `LEDS_KTD2692`, `LEDS_LM3601X`, `LEDS_MAX77693`, `LEDS_MT6360`, `LEDS_MT6370_FLASH`, `LEDS_QCOM_FLASH`, `LEDS_RT4505`, `LEDS_RT8515`, `LEDS_SGM3140`, `LEDS_SY7802`, and `LEDS_TPS6131X`.
- Several options use `depends on V4L2_FLASH_LED_CLASS || !V4L2_FLASH_LED_CLASS` to avoid invalid modular combinations while allowing builds without V4L2 flash support.
- `select` statements pull helper libraries such as `LEDS_EXPRESSWIRE`, `REGMAP`, or `REGMAP_I2C`.

## Control Flow
Kconfig exposes flash driver options only when `LEDS_CLASS_FLASH` is enabled. Each selected symbol is consumed by `drivers/leds/flash/Makefile`, causing the matching driver object to build. The help text documents each device family and expected module names.

## Dependencies
Dependencies include `OF`, `GPIOLIB`, `PINCTRL`, `I2C`, `MFD_*`, `LEDS_CLASS_MULTICOLOR`, `REGMAP`, and optional V4L2 flash class constraints. PMIC drivers depend on their parent MFD symbols so they can retrieve parent regmaps and platform data.

## Integration Points
This file is sourced from the top-level LED Kconfig and maps to the flash Makefile. It integrates LED flash class support with V4L2 flash class availability, MFD parent devices, I2C device matching, and device-tree backed platform drivers.

## Risks
The V4L2 dependency idiom is subtle and easy to break for module builds. Missing `select REGMAP_I2C` or parent MFD dependencies would lead to compile or probe failures. Adding a driver to Kconfig without updating the Makefile leaves it selectable but unbuilt.

## Test/Build Signals
Build signals are per-symbol object inclusion in `drivers/leds/flash/Makefile`. Allmodconfig should catch dependency mistakes, while targeted configs should verify each selected flash driver builds only when `LEDS_CLASS_FLASH` is enabled.
