# Research: sources/linux/drivers/gpio/gpio-wm831x.c

## Purpose

This file provides gpiolib support for Wolfson WM831x PMIC GPIOs. It exposes the PMIC's GPIO pins as a sleepable gpio chip, supports value and direction operations, maps GPIO lines to PMIC IRQs, and implements selected pin configuration options such as open-drain, push-pull, and input debounce.

## Important APIs/Data Structures

`struct wm831x_gpio` stores the parent `struct wm831x` and an embedded gpio chip copied from `template_chip`. Core callbacks are `wm831x_gpio_direction_in`, `wm831x_gpio_direction_out`, `wm831x_gpio_get`, `wm831x_gpio_set`, `wm831x_gpio_to_irq`, `wm831x_set_config`, and `wm831x_gpio_set_debounce`. When debugfs is enabled, `wm831x_gpio_dbg_show` reports direction, level, pull, power domain, inversion, output type, tristate, and raw register state.

## Control Flow

Probe obtains the parent WM831x from the MFD device, copies the template chip, sets `ngpio` from `wm831x->num_gpio`, chooses either platform GPIO base or dynamic base, and registers the chip with `devm_gpiochip_add_data`. Direction changes update per-GPIO control registers and account for the `has_gpio_ena` polarity. Output direction configures the pin first and sets the level afterward. IRQ mapping uses the PMIC irq domain and `WM831X_IRQ_GPIO_1 + offset`.

## Dependencies

The driver depends on platform MFD child registration, gpiolib, WM831x core register helpers, WM831x platform data, WM831x GPIO and IRQ definitions, irq domain mapping, pinconf constants, seq_file debug output, and cleanup helpers for debug label duplication.

## Integration Points

It binds the `"wm831x-gpio"` platform child and copies the firmware node from the parent device. Consumers integrate through gpiolib and, for interrupts, through `to_irq` mapping into `wm831x->irq_domain`. Platform data may provide a legacy static gpio base; otherwise the chip uses dynamic numbering.

## Risks

Debounce programming only works when the pin is in an accepted GPIO function mode and only for two supported timing ranges, so unsupported values return `-EINVAL` or `-EBUSY`. Direction semantics depend on `has_gpio_ena`, where tristate interpretation is inverted compared with some variants. Register read failures propagate through get and debug paths.

## Test/Build Signals

Build signals include `subsys_initcall(wm831x_gpio_init)`, `module_exit(wm831x_gpio_exit)`, `MODULE_ALIAS("platform:wm831x-gpio")`, and `MODULE_DESCRIPTION("GPIO interface for WM831x PMICs")`. Runtime checks should cover chip registration with variant-specific `num_gpio`, direction/value register updates, IRQ mapping, set_config open-drain/push-pull/debounce paths, and debugfs output when configured.
