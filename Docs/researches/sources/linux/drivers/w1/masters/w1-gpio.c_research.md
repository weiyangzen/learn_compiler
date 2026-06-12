# Research: sources/linux/drivers/w1/masters/w1-gpio.c

## Purpose
`w1-gpio.c` implements a platform-device 1-Wire bus master using Linux GPIO descriptors. It adapts a GPIO line, and optionally a second external pull-up GPIO, into the generic `struct w1_bus_master` callbacks consumed by the w1 core.

## Important APIs/data structures
- `struct w1_gpio_ddata`: stores the data GPIO, optional pull-up GPIO, and pending strong-pullup duration.
- `w1_gpio_read_bit()` / `w1_gpio_write_bit()`: bit-level GPIO callbacks.
- `w1_gpio_set_pullup()`: optional strong-pullup callback used when gpiolib open-drain emulation is active.
- `w1_gpio_probe()` / `w1_gpio_remove()`: platform driver lifecycle.
- `w1_add_master_device()` / `w1_remove_master_device()`: integration with the w1 core.

## Control flow
- Probe allocates driver data and a `w1_bus_master`, decides whether gpiolib should emulate open drain, obtains GPIO index 0 for data and optional GPIO index 1 for external pull-up, and installs read/write callbacks.
- If gpiolib open-drain emulation is used, `set_pullup` is assigned so the core can request a timed high-drive pulse after a write.
- Probe registers the master with `w1_add_master_device()`, enables the external pull-up GPIO if present, and stores the master in platform driver data.
- Remove disables the external pull-up GPIO and unregisters the w1 master.

## Dependencies
- GPIO descriptor consumer API (`devm_gpiod_get_index()`, `gpiod_set_value()`, `gpiod_get_value()`).
- Platform driver and device property APIs.
- Generic w1 master registration via `<linux/w1.h>`.
- Device-tree match table with compatible string `w1-gpio`.

## Integration points
- Provides a `struct w1_bus_master` to `w1_int.c`.
- Supplies low-level bit operations used by `w1_io.c` fallback byte/block helpers.
- Optional `linux,open-drain` property changes how the GPIO is requested.
- Optional second GPIO can control an external pull-up rail.

## Risks
- Strong-pullup behavior uses `gpiod_set_raw_value()` to override open-drain emulation, so incorrect GPIO polarity or wiring can overdrive the bus.
- The data line must actually support open-drain behavior, either in hardware or through gpiolib emulation.
- Timing accuracy depends on GPIO latency and the generic bit-banging path.
- Probe enables the pull-up GPIO only after master registration; early scans may depend on hardware defaults.

## Test/build signals
- Builds as the `w1-gpio` platform driver with `module_platform_driver()`.
- Runtime master registration should create a `w1_bus_masterN` device under the w1 bus.
- Expected device-tree match: `compatible = "w1-gpio"`.
- Functional signal: discovered 1-Wire slaves appear under the registered master after the w1 search thread runs.
