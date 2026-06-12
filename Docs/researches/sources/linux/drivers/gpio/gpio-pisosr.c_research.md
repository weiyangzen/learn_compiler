# Research: sources/linux/drivers/gpio/gpio-pisosr.c

## Purpose
This SPI GPIO driver exposes parallel-in serial-out shift registers as input-only GPIO chips. It optionally pulses a load GPIO before each SPI read to latch current parallel inputs.

## Important APIs/Data Structures
`struct pisosr_gpio` contains the gpiochip, SPI device, read buffer and size, optional `load` GPIO descriptor, and mutex. `template_chip` defines input-only GPIO operations with `can_sleep = true`.

## Control Flow
Probe copies the template chip, optionally overrides `ngpio` from device tree, allocates a byte buffer, gets the optional load GPIO, initializes the mutex, and registers the gpiochip. Each `get` or `get_multiple` calls `pisosr_gpio_refresh()`, which toggles the load GPIO if present and then reads `buffer_size` bytes from SPI.

## Dependencies
The driver depends on SPI, optional GPIO consumer support for the load pin, device-tree property reading, bitmap helpers, and GPIO core.

## Integration Points
It matches SPI ID and OF compatible `pisosr-gpio`. Consumers see an input-only gpiochip whose width defaults to 8 and can be expanded with `ngpios`.

## Risks
`pisosr_gpio_get()` ignores the return value from refresh, so stale buffer data may be returned on SPI errors. Bit order is fixed as byte index `offset / 8`, bit `offset % 8`; hardware wired with different shift order requires external description or adaptation. Every read refreshes the full shift chain, which can be costly for high-frequency consumers.

## Test/Build Signals
Build requires SPI and GPIO support. Runtime validation should verify load pulse timing, SPI read width for non-multiple-of-8 GPIO counts, single and bulk reads, and behavior when the optional load GPIO is absent.
