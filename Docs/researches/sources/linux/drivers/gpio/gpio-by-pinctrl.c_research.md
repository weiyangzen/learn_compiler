# Research: sources/linux/drivers/gpio/gpio-by-pinctrl.c

## Purpose
Small platform GPIO provider that implements GPIO operations by forwarding to pinctrl GPIO and pinconf APIs. It is intended for firmware-backed pin controllers such as SCMI pinctrl GPIO.

## Important APIs and Data Structures
The only runtime object is a dynamically allocated `struct gpio_chip`. Important callbacks are `pin_control_gpio_get_direction()`, `pin_control_gpio_direction_output()`, `pin_control_gpio_get()`, and `pin_control_gpio_set()`. It uses pinconf parameters `PIN_CONFIG_OUTPUT_ENABLE` and `PIN_CONFIG_LEVEL`.

## Control Flow
Probe allocates a gpiochip, sets dynamic base numbering, installs generic request/free callbacks, and registers with `devm_gpiochip_add_data()`. Direction and value queries call `pinctrl_gpio_get_config()`. Value writes pack `PIN_CONFIG_LEVEL` with `pinconf_to_config_packed()` and call `pinctrl_gpio_set_config()`.

## Dependencies
Depends on the GPIO core, `gpiolib.h`, pinctrl consumer APIs, and a pin controller that implements the relevant GPIO config hooks.

## Integration Points
OF compatible is `scmi-pinctrl-gpio`. GPIO requests are passed through `gpiochip_generic_request()` and `gpiochip_generic_free()`, so pin ownership is mediated by pinctrl.

## Risks
`ngpio` is not set in this file, so the provider must rely on core or firmware behavior outside this source; if not populated, registration can be unusable. All behavior depends on pinctrl support for output-enable and level configs, and unsupported configs propagate errors directly.

## Test and Build Signals
Build signal is successful compilation against pinctrl and gpiolib internals. Runtime validation should check gpiochip registration, line count, direction reads, and that get/set operations succeed through the backing pin controller.
