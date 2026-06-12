# Research: sources/linux/drivers/hid/hid-mcp2221.c

## Purpose

This file implements a HID driver for the Microchip MCP2221/MCP2221A USB-to-I2C bridge. It exposes the device primarily as an I2C adapter and, when configured and enabled by kernel options, also exposes GPIO lines and IIO voltage channels for ADC/DAC functions.

## Important APIs and data structures

- `struct mcp2221` holds all per-device state: HID device, `i2c_adapter`, mutex, completion, delayed IIO init work, command buffers, receive-buffer tracking, status, I2C clock divider, GPIO mode/direction state, optional `gpio_chip`, and optional IIO channel/ADC/DAC state.
- `struct mcp_set_gpio` and `struct mcp_get_gpio` model the GPIO HID command layouts.
- `mcp_i2c_algo` implements `i2c_algorithm` with `.master_xfer`, `.smbus_xfer`, and `.functionality`.
- Optional IIO support uses `struct mcp2221_iio`, `mcp2221_info`, and dynamically built `iio_chan_spec` entries.
- Module parameters include `gpio_mode_enforce` and `i2c_clk_freq`.

## Control flow

Probe allocates device state, parses reports, starts and opens HID without default input binding, installs a managed cleanup action, starts HID IO, clamps and programs the I2C clock divider, registers an I2C adapter, optionally registers a GPIO chip, checks or fixes GPIO pin function, and optionally schedules delayed IIO setup. I2C operations hold the device mutex, power the HID device fully, send output reports, and wait for `mcp2221_raw_event` to translate the corresponding input report into `mcp->status`. Simple writes are chunked into at most 60 payload bytes per report. Reads issue a read request, then poll `MCP2221_I2C_GET_DATA` until the requested buffer is filled. SMBus paths wrap the same command protocol for byte, word, block, and block process operations. GPIO operations send `MCP2221_GPIO_GET` or `MCP2221_GPIO_SET` commands and use `gp_idx` so the raw-event parser can copy back the selected pin state. IIO delayed work reads SRAM/flash settings, derives channels from GP pin modes, and registers an IIO device when ADC/DAC functions are present.

## Dependencies

The driver depends on HID raw report transport, completions, mutexes, I2C core, optional gpiolib, optional IIO, ACPI companion propagation for the adapter, and Microchip IDs from `hid-ids.h`. It uses managed device helpers for cleanup, I2C adapter registration, GPIO chip registration, IIO allocation, and IIO registration.

## Integration points

The main integration is an I2C master adapter named `MCP2221 usb-i2c bridge`, with `I2C_CLASS_HWMON` and SMBus functionality advertised through `mcp_i2c_func`. GPIO integration is through a `mcp2221_gpio` chip with four sleepable GPIOs. IIO integration exposes voltage ADC channels and one DAC output based on SRAM pin modes unless GPIO mode is enforced. The HID device table matches Microchip MCP2221 USB devices and autoloads through `MODULE_DEVICE_TABLE`.

## Risks

The device protocol does not uniquely tag all responses, so the driver relies on strict command serialization; any unsynchronized command path would corrupt state. Several operations depend on timing delays and retry limits, especially repeated writes, read polling, SRAM/flash setup, and I2C bus recovery. `mcp_set_i2c_speed` returns zero even after cancel handling, so callers only see hard send/wait failures indirectly. GPIO and IIO compete for GP pin function, making `gpio_mode_enforce` and SRAM mode parsing important for avoiding unexpected pin reconfiguration. Long I2C reads rely on incremental raw-event copies into caller buffers, so size and status parsing are central correctness points.

## Test and build signals

Build signals include `module_hid_driver(mcp2221_driver)`, `MODULE_DEVICE_TABLE`, I2C algorithm registration, optional `IS_REACHABLE(CONFIG_GPIOLIB)` and `IS_REACHABLE(CONFIG_IIO)` blocks, and GPL v2 metadata. Runtime signals include successful HID parse/open, I2C speed programming, `devm_i2c_add_adapter` success, optional gpiochip/IIO registration, successful I2C transfers returning the message count, and raw-event statuses mapping device errors to `-ENXIO`, `-ETIMEDOUT`, `-EAGAIN`, or `-EIO`.
