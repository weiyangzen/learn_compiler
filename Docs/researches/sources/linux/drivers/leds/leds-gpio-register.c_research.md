# Research: sources/linux/drivers/leds/leds-gpio-register.c

## Purpose
`leds-gpio-register.c` provides an `__init` helper for board files to register a `leds-gpio` platform device while safely copying platform data.

## Important APIs/Data Structures
The exported helper is `gpio_led_register_device(int id, const struct gpio_led_platform_data *pdata)`. It copies the top-level platform data structure and duplicates the `pdata->leds` array with `kmemdup()`.

## Control Flow
The helper rejects zero LEDs, duplicates the LED array, and calls `platform_device_register_resndata()` for a device named `leds-gpio`. If platform-device registration fails, it frees the copied LED array and returns the error pointer.

## Dependencies
It depends on GPIO LED platform-data definitions, platform-device registration, dynamic memory allocation, and `ERR_PTR()` error conventions.

## Integration Points
Board initialization code can call this helper instead of declaring static platform-device structures. It feeds the main `leds-gpio.c` driver. The local Makefile builds it from `CONFIG_LEDS_GPIO_REGISTER`.

## Risks
The helper only copies the `leds` array, not any deeper objects referenced by LED entries. It is marked `__init`, so it is intended for early board setup and not runtime use.

## Test/Build Signals
Build signal: `CONFIG_LEDS_GPIO_REGISTER` maps to `leds-gpio-register.o`. Tests should verify zero-count rejection, allocation failure handling, and successful platform device registration with copied LED descriptors.
