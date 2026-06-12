# Research: sources/linux/drivers/power/reset/gpio-poweroff.c

## Purpose
Implements a generic device-tree GPIO-based poweroff handler.

## Important APIs/Data Structures
`struct gpio_poweroff` stores the GPIO descriptor and timing/active-delay parameters. Main functions are `gpio_poweroff_do_poweroff`, `gpio_poweroff_probe`, and `gpio_poweroff_driver` with OF compatible `gpio-poweroff`.

## Control Flow
Probe reads properties for input/output mode and delay timings, obtains the GPIO, initializes it to the inactive state, and registers a managed `SYS_OFF_MODE_POWER_OFF` handler. The handler toggles the GPIO active, waits, optionally toggles inactive and active again according to delays, then returns if hardware did not power off.

## Dependencies
Depends on OF/property APIs, GPIO consumer descriptors, delays, platform devices, and sys-off handlers.

## Integration Points
Selected by `POWER_RESET_GPIO`; it lets board DTs wire arbitrary power-control GPIOs into the kernel shutdown path.

## Risks
Timing properties must match board power circuitry. Optional input mode and active-low handling rely on GPIO descriptor flags. If hardware ignores the signal, shutdown returns after the delay sequence.

## Test/Build Signals
Build with OF and GPIO consumer support. Runtime tests should validate active/inactive delay properties, polarity, optional input mode, and poweroff behavior with a GPIO monitor.
