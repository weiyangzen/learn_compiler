# Research: sources/linux/drivers/gpio/gpio-adp5520.c

## Purpose
This platform driver exposes the GPIO block inside the Analog Devices ADP5520 MFD device. It provides simple GPIO input/output operations through the parent ADP5520 register access helpers.

## Important APIs/Data Structures
- `struct adp5520_gpio` stores the parent device pointer, GPIO chip, and cached output state.
- GPIO callbacks implement `get`, `set`, `direction_input`, and `direction_output`.
- Platform data from the parent supplies the number of GPIOs and optional GPIO base.

## Control Flow
`adp5520_gpio_probe()` retrieves the parent MFD data and platform data, allocates driver state, initializes GPIO chip fields, configures all pins as GPIO-capable lines, and registers the chip. GPIO callbacks read or update parent registers through ADP5520 helper functions.

## Dependencies
The driver depends on the ADP5520 MFD core, platform device creation by that core, gpiolib, and register helper APIs from `<linux/mfd/adp5520.h>`.

## Integration Points
It is built by `CONFIG_GPIO_ADP5520`, binds to platform alias `adp5520-gpio`, and exposes the MFD child GPIO block through `devm_gpiochip_add_data()`.

## Risks
The driver assumes the parent MFD initialized register access and supplied valid platform data. Cached output state can diverge if another function writes the same registers. Direction and value updates share register fields, so bit masks must stay aligned with the MFD definitions.

## Test/Build Signals
Compilation validates ADP5520 MFD headers and gpiolib callbacks. Runtime signals are successful child platform probe, register initialization, and a GPIO chip matching the parent-reported line count.
