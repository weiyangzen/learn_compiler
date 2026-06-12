# Research: sources/linux/drivers/i2c/muxes/i2c-mux-gpio.c

## Purpose

This platform driver controls an I2C mux using one or more GPIO lines. It creates a child adapter for each configured GPIO value and drives the select lines before downstream transfers.

## Important APIs/Data Structures

- `struct gpiomux` contains platform/firmware data, GPIO count, and GPIO descriptor array.
- `i2c_mux_gpio_set` writes all mux GPIOs as a bit array.
- `i2c_mux_gpio_select` sets the requested channel value and optionally waits `settle_time`.
- `i2c_mux_gpio_deselect` sets the configured idle state.
- `i2c_mux_gpio_probe_fw` extracts parent adapter, channel values, idle state, and settle time from OF or ACPI firmware.
- `i2c_mux_gpio_probe` allocates the mux core, obtains GPIOs, chooses initial state, and adds child adapters.

## Control Flow

- Probe first fills mux data from firmware or platform data, then gets the parent adapter by bus number.
- It allocates a mux core sized for all channel values and stores GPIO descriptor storage in the mux allocation.
- The driver computes whether the mux can be mux-locked by comparing GPIO controller ancestry to the same root adapter.
- GPIO descriptors are requested with an initial output level based on idle state or the first channel.
- For each channel value, the driver adds a child adapter, optionally with numbered bus IDs from `base_nr`.
- Remove deletes adapters and releases the parent adapter reference.

## Dependencies

- Generic I2C mux core and GPIO consumer APIs.
- Firmware parsing through OF or ACPI, or legacy platform data from `linux/platform_data/i2c-mux-gpio.h`.
- Optional GPIO controller ancestry checks through `i2c_root_adapter`.
- Timing waits through `fsleep`.

## Integration Points

- OF binding uses `i2c-parent`, child `reg` values, `idle-state`, `settle-time-us`, and `mux-gpios`.
- ACPI mode expects the mux device as a direct child of the I2C bus it muxes.
- Each channel adapter receives downstream devices through normal I2C core enumeration.

## Risks

- Incorrect GPIO bit ordering or child `reg` values select the wrong physical channel.
- Idle state `I2C_MUX_GPIO_NO_IDLE` leaves the mux on the last selected channel after transfers.
- Mux-lock detection depends on GPIO controller placement; wrong locking can affect nested I2C GPIO expanders.
- Firmware with no child nodes or no GPIOs causes probe failure.

## Test/Build Signals

- Build signal: requires `CONFIG_I2C_MUX_GPIO` and `GPIOLIB`.
- Probe signal: logs the number of ports and parent adapter; mux-locked mode logs when detected.
- Runtime signal: GPIO values change to channel values during transfers and to idle value after deselect when configured.
- Negative signal: missing parent adapter defers probe; missing GPIOs return an error.
