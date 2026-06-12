# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_gpio.h

## Purpose
This header provides BCM63xx GPIO initialization and a small CPU-dependent query for the number of available GPIOs.

## Important APIs/Data Structures
The API is `bcm63xx_gpio_init()`, `bcm63xx_gpio_count()`, and the direction constants `BCM63XX_GPIO_DIR_OUT` and `BCM63XX_GPIO_DIR_IN`.

## Control Flow
Platform startup calls `bcm63xx_gpio_init()`. Consumers that need sizing information call `bcm63xx_gpio_count()`, which branches on `bcm63xx_get_cpu_id()` to return the per-SoC GPIO count.

## Dependencies
The header includes `linux/init.h` and `bcm63xx_cpu.h`. It therefore depends on CPU identification being initialized before consumers use the count helper.

## Integration Points
It integrates generic GPIO setup with the BCM63xx CPU-identification layer and provides a shared count helper for board code or GPIO controller registration.

## Risks
The count helper hardcodes per-CPU values, so new SoCs or corrections require header maintenance. Returning a default of 37 for `BCM6348` and the `default` case also means unsupported IDs could be mischaracterized rather than rejected.

## Test/Build Signals
Build signals are straightforward. Runtime signals are correct GPIO controller sizing and successful GPIO initialization on each supported CPU variant.
