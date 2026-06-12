# Research: sources/linux/drivers/gpio/gpio-elkhartlake.c

## Purpose
Intel Elkhart Lake PSE GPIO auxiliary-bus driver. It is a thin adapter around the shared Tangier GPIO implementation.

## Important APIs and Data Structures
The driver allocates and fills `struct tng_gpio`, using platform data `struct ehl_pse_io_data` from the auxiliary device. It sets `info.ngpio` to 30 and configures Elkhart Lake wake register offsets.

## Control Flow
`ehl_gpio_probe()` retrieves auxiliary platform data, allocates Tangier GPIO state, maps the provided memory resource, copies the IRQ, sets dynamic base and line count, fills wake register constants, and calls `devm_tng_gpio_probe()`. The resulting state is stored with `auxiliary_set_drvdata()`.

## Dependencies
Depends on the auxiliary bus, `linux/ehl_pse_io_aux.h`, and `gpio-tangier.h`. It imports the `GPIO_TANGIER` namespace and reuses `tng_gpio_pm_ops`.

## Integration Points
Auxiliary device ID is `EHL_PSE_IO_NAME "." EHL_PSE_GPIO_NAME`. The actual GPIO behavior and IRQ/PM implementation are delegated to the Tangier GPIO core.

## Risks
The driver has little local validation beyond missing platform data and mapping failures. Any behavioral changes in `devm_tng_gpio_probe()` affect this driver. The fixed line count of 30 must match the EHL PSE controller.

## Test and Build Signals
Build requires auxiliary bus, Elkhart Lake PSE IO headers, and the Tangier GPIO implementation. Runtime signals are successful auxiliary match, platform data presence, memory mapping, Tangier probe success, and PM callback operation through `tng_gpio_pm_ops`.
