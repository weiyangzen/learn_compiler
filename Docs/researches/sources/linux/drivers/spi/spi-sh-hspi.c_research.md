# Research: sources/linux/drivers/spi/spi-sh-hspi.c

## Purpose

This file implements the SuperH HSPI bus controller. It is a compact polling-based SPI host driver for 8-bit transfers, manually controlling hardware chip select and programming a simple divisor search for each transfer.

## Important APIs and Data Structures

- `struct hspi_priv` stores the MMIO base, SPI controller, device, and clock.
- `hspi_hw_setup()` chooses the closest divider settings, applies CPOL/CPHA, clears status, and enables master/CS-control mode.
- `hspi_transfer_one_message()` is the main SPI message callback and performs byte-by-byte TX/RX through transmit and receive buffer registers.

## Control Flow

Probe obtains the MMIO resource, allocates a host, gets the clock, maps registers, enables runtime PM, configures controller mode bits and 8-bit word support, and registers the controller.

For each message, the transfer loop sets up hardware when CS is newly asserted, enables CS, waits for transmit availability, writes one byte, waits for receive full, reads one byte, records actual length, handles transfer delay, and deasserts CS when requested by `cs_change` or at the end of the message.

## Dependencies

The driver depends on the SPI core, platform devices, clocks, MMIO access, runtime PM, delays, and OF matching. It includes an interrupt header but transfer completion is implemented by polling status bits with short microsecond delays.

## Integration Points

The OF compatible string is `"renesas,hspi"`, and the platform alias is `"sh-hspi"`. The controller advertises CPOL and CPHA mode bits, 8-bit words, automatic runtime PM, and `transfer_one_message`. It uses the platform device ID as the SPI bus number.

## Risks

The status polling timeout is fixed at 256 iterations of 10 microseconds, so slow or stalled hardware returns `-ETIMEDOUT`. The driver increments `actual_length` by the full transfer length even if the byte loop breaks early after an error. Only 8-bit transfers are supported. Clock divider selection scans a small hardware range on each transfer and accepts the closest rate, not necessarily a rate less than or equal to the request.

## Test and Build Signals

The file registers with `module_platform_driver(hspi_driver)`. Probe errors cover missing resources, host allocation, clock acquisition, MMIO mapping, and controller registration. Runtime diagnostics include `dev_dbg()` speed reporting and `dev_err()` timeout logging.
