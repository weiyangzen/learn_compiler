# Research: sources/linux/drivers/reset/reset-gpio.c

## Purpose
This file implements a generic auxiliary-bus reset controller for reset lines represented by GPIOs.

## Important APIs/data structures
`struct reset_gpio_priv` stores the reset GPIO descriptor and `reset_controller_dev`. `reset_gpio_ops` implements assert, deassert, and status. `reset_gpio_fwnode_xlate()` validates firmware args against the GPIO platform data attached by the reset core.

## Control flow
The reset core creates a `reset.gpio` auxiliary device when a consumer uses `reset-gpios`. Probe receives `fwnode_reference_args` as platform data, acquires the GPIO with `devm_gpiod_get()`, configures one reset line with two-cell fwnode translation, and registers the controller. Assert/deassert set the GPIO logical value.

## Dependencies
The driver depends on `GPIOLIB`, auxiliary bus, GPIO consumer APIs, fwnode properties, and reset-controller APIs.

## Integration points
It pairs with the GPIO fallback machinery in `drivers/reset/core.c`. The auxiliary ID is `reset.gpio`; Kconfig `RESET_GPIO` selects `AUXILIARY_BUS`.

## Risks
Only one reset line is exposed per auxiliary device. Translation is strict and expects the same fwnode args used to create the device. Incorrect GPIO polarity in firmware will invert reset behavior.

## Test/build signals
Built by `CONFIG_RESET_GPIO`. Runtime signal is successful creation by reset core and auxiliary probe after a consumer requests `reset-gpios`.
