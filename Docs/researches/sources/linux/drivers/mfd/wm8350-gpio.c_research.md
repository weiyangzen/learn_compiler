# Research: sources/linux/drivers/mfd/wm8350-gpio.c

## Purpose
This file provides the low-level GPIO configuration helper for WM8350 devices. It programs direction, alternate function, polarity/type, pull resistors, inversion/interrupt mode, and debounce settings behind one exported configuration function.

## Important APIs/data structures
The only exported symbol is `wm8350_gpio_config()`. Private helpers are `gpio_set_dir()`, `wm8350_gpio_set_debounce()`, `gpio_set_func()`, `gpio_set_pull_up()`, `gpio_set_pull_down()`, `gpio_set_polarity()`, and `gpio_set_invert()`. GPIO function selection is encoded across `WM8350_GPIO_FUNCTION_SELECT_1` through `_4`, with four bits per GPIO for GPIOs 0 through 12. Direction and function changes use the WM8350 security unlock/lock helpers when they touch protected registers.

## Control flow
`wm8350_gpio_config()` first enforces mutually exclusive pull-up and pull-down state by clearing the opposite side before enabling the requested pull. It then programs inversion, polarity, debounce, direction, and finally function selection. Any helper failure before the final function write returns `-EIO`; `gpio_set_func()` returns `-EINVAL` for unsupported GPIO numbers and otherwise locks the device again before returning.

## Dependencies
The file depends on WM8350 core register helpers, GPIO constants, and PMIC register definitions. It uses no gpiolib API directly; it is a hardware programming helper intended for a WM8350 GPIO child driver or board/platform initialization code.

## Integration points
The WM8350 GPIO platform device is registered by `wm8350_device_init()`, and that child driver can call `wm8350_gpio_config()` to apply per-pin settings. Board-specific platform init can also use this helper when configuring pins early.

## Risks
The function does not validate all enum-style arguments before writing them, so invalid direction, polarity, pull, invert, or debounce values can be interpreted as the helper's default branch. Error reporting collapses many hardware failures to `-EIO`, losing the original regmap error code. Function selection is implemented with a long switch and only supports GPIO 0-12; adding hardware with more pins requires updates. Lock/unlock pairs around protected writes mean a failure during one protected sequence still attempts to relock, but callers should not assume atomic rollback of earlier GPIO changes.

## Test/build signals
Build coverage requires WM8350 core and GPIO headers. Runtime validation should confirm GPIO function registers change as expected for each supported pin, pull-up and pull-down are never both enabled, protected register writes succeed only through unlock/lock paths, and invalid GPIO numbers return an error. Hardware testing should include alternate-function pins and interrupt polarity/debounce behavior.
