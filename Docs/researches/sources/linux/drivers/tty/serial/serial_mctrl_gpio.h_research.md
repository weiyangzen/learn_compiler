# Research: sources/linux/drivers/tty/serial/serial_mctrl_gpio.h

## Purpose
`serial_mctrl_gpio.h` declares the GPIO modem-control helper API for UART drivers and provides no-op stubs when GPIOLIB is disabled. It lets drivers support optional modem GPIOs without conditional logic at every call site.

## Important APIs/Data Structures
- `enum mctrl_gpio_idx` defines GPIO line indexes for CTS, DSR, DCD, RNG/RI, RTS, DTR, and `UART_GPIO_MAX`.
- `struct mctrl_gpios` is opaque to callers.
- GPIOLIB-enabled declarations cover setting outputs, reading inputs/outputs, retrieving a `gpio_desc`, initialization with or without automatic IRQ handling, modem-status IRQ enable/disable, and wake IRQ enable/disable.
- GPIOLIB-disabled inline stubs preserve signatures and return neutral values.

## Control Flow
- Drivers include the header, call `mctrl_gpio_init()` or `_noauto()`, then use set/get and enable/disable helpers from UART callbacks.
- When GPIOLIB is absent, init returns `NULL`, setters do nothing, getters leave the caller's modem bitmask unchanged, and descriptor lookup returns `NULL`.

## Dependencies
- Includes Linux error, device, and GPIO consumer headers; forward-declares `struct uart_port`.
- The concrete implementation is in `serial_mctrl_gpio.c`.

## Integration Points
- Used by serial drivers that want firmware-described GPIO modem lines while remaining buildable without GPIO support.
- Exposes the `UART_GPIO_RI` alias for `UART_GPIO_RNG` to match common modem terminology.

## Risks
- Callers must handle both `NULL` and `ERR_PTR()` returns from init depending on configuration and acquisition failures.
- Stubbed success-like behavior can hide missing GPIO support unless drivers explicitly require it.
- Enum ordering must match the implementation descriptor table.

## Test/Build Signals
- Build validation should cover both `CONFIG_GPIOLIB=y` and disabled configurations.
- Runtime validation is through drivers using the API: modem output GPIOs follow `TIOCM_RTS/DTR`, input GPIOs update `TIOCM_*`, and absent GPIOs leave behavior unchanged.
