# Research: sources/linux/include/linux/platform_data/gpio/gpio-amd-fch.h

## Purpose
This header defines platform data and register indices for the AMD FCH GPIO driver. It lists board-relevant GPIO register numbers and names the platform driver.

## Important APIs/data structures
- `AMD_FCH_GPIO_DRIVER_NAME` is the driver name string `gpio_amd_fch`.
- `AMD_FCH_GPIO_REG_*` constants encode register indices for GPIO49, GPIO50, GPIO51, DEVSLP pins, speaker, GEVT-related pins, and other board GPIOs.
- `struct amd_fch_gpio_pdata` provides the number of GPIO entries, an array of register indices, and an array of GPIO names.

## Control flow
Platform setup provides parallel arrays of GPIO register indices and names. The AMD FCH GPIO driver uses them during probe to expose the selected GPIO lines through gpiolib.

## Dependencies
The header is self-contained and uses standard C pointer/integer types. It intentionally does not include gpiolib headers.

## Integration points
Board/platform descriptions and the AMD FCH GPIO driver integrate through this pdata, especially for firmware/platforms that only expose a subset of GPIO registers.

## Risks
The `gpio_reg` and `gpio_names` arrays must have at least `gpio_num` entries and remain aligned. A typo exists in the constant prefix `AMT_FCH_GPIO_REG_GEVT22`, so users must reference the actual defined symbol. Wrong register indices expose or control the wrong pins.

## Test/build signals
Build signals include platform code compiling against the constants and pdata. Runtime checks should verify exported GPIO names, register access, and basic get/set direction behavior for each listed pin.
