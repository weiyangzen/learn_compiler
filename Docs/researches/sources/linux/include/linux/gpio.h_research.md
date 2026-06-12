# Research: sources/linux/include/linux/gpio.h

## Purpose
This header is the legacy bulk GPIO include for global GPIO-number APIs. Its own comment says it must not be included by new code; new GPIO drivers should include driver-specific headers and consumers should include `linux/gpio/consumer.h`.

## Important APIs/Data Structures
When legacy gpiolib is enabled, the header exposes global-number helpers such as `gpio_is_valid()`, `gpio_request()`, `gpio_free()`, `gpio_direction_input()`, `gpio_direction_output()`, raw get/set helpers, cansleep get/set helpers, `gpio_to_irq()`, `gpio_request_one()`, and `devm_gpio_request_one()`. It also defines legacy request flags `GPIOF_IN`, `GPIOF_OUT_INIT_LOW`, and `GPIOF_OUT_INIT_HIGH`.

## Control Flow
Legacy callers request a numeric GPIO, configure direction, get or set values, optionally map it to an IRQ, and free it. With `CONFIG_GPIOLIB`, many helpers translate the global number to a descriptor with `gpio_to_desc()` and delegate to descriptor APIs. Without gpiolib, stubs return errors, false, or warnings.

## Dependencies
The header depends on basic types and conditionally includes `linux/gpio/consumer.h`. Stub paths depend on kernel warning and errno helpers.

## Integration Points
Old platform data, board files, and legacy drivers still using global GPIO numbers include this file. It bridges the deprecated numeric API to the descriptor-based consumer API when gpiolib is present.

## Risks
New code should avoid this header. Global GPIO numbers are less explicit than descriptors and are disabled behind `CONFIG_GPIOLIB_LEGACY`. Stub implementations can warn if callers try to operate on GPIOs without gpiolib support.

## Test/Build Signals
Build signals include `CONFIG_GPIOLIB`, `CONFIG_GPIOLIB_LEGACY`, and disabled combinations. Runtime signals include successful descriptor translation, request/free balance, direction and value correctness, IRQ mapping, and expected `-ENOSYS` or warning behavior when support is unavailable.
