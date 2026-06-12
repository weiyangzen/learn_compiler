# Research: sources/linux/drivers/mux/gpio.c

## Purpose
This platform driver implements a single mux controller driven by an array of GPIO lines. The selected mux state is encoded as the binary value driven onto the GPIO array.

## Important APIs/Data Structures
- `struct mux_gpio` stores the acquired `struct gpio_descs *`.
- `mux_gpio_set()` converts the requested state to a bitmap and calls `gpiod_multi_set_value_cansleep()`.
- `mux_gpio_probe()` allocates the mux chip, acquires GPIOs, configures state count and optional idle state, enables an optional regulator, and registers the controller.

## Control Flow
Probe counts `mux` GPIOs, allocates one mux control, fetches the GPIO array as outputs initially low, sets `states = BIT(pins)`, validates optional `idle-state`, enables optional `mux` supply, and registers with mux-core. Runtime state changes write all GPIO lines in one multi-set operation.

## Dependencies
The driver depends on platform devices, OF match `gpio-mux`, gpiolib consumer APIs, device properties, regulator consumer APIs, and mux provider APIs.

## Integration Points
Device-tree nodes with `compatible = "gpio-mux"` provide GPIO specifiers and mux consumer phandles. Mux-core invokes `mux_gpio_set()` on selection and idle transitions.

## Risks
`BIT(pins)` can overflow the storage type if an unrealistic number of GPIOs is described, and the set path relies on `BITS_PER_TYPE(state)` for the bitmap width. GPIO ordering in firmware is semantically significant because bit positions directly define mux states. Optional regulator errors other than `-ENODEV` block probe.

## Test/Build Signals
Build is controlled by `CONFIG_MUX_GPIO`. Runtime signals include `dev_err_probe()` messages for GPIO/supply acquisition and an info log reporting the registered mux width.
