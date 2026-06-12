# Research: sources/linux/drivers/spi/spi-loongson-core.c

## Purpose
`spi-loongson-core.c` contains shared Loongson SPI controller logic used by both PCI and platform front-ends. It programs Loongson byte registers, handles chip-select, clock divisor, mode setup, PIO byte transfers, and suspend/resume state save/restore.

## Important APIs/data structures
- `struct loongson_spi` is defined in `spi-loongson.h` and stores the controller, MMIO base, cached registers, current mode/speed, and clock rate.
- Exported `loongson_spi_init_controller()` allocates/configures/registers a `spi_controller` for a mapped register base.
- Exported `loongson_spi_dev_pm_ops` supplies suspend/resume callbacks for bus wrappers.
- Core callbacks include `loongson_spi_setup`, `loongson_spi_prepare_message`, `loongson_spi_transfer_one`, `loongson_spi_unprepare_message`, and `loongson_spi_set_cs`.

## Control flow
Front-end drivers call `loongson_spi_init_controller()` after mapping registers. The core allocates a devm host, sets mode bits, callbacks, four chip-selects, retrieves an optional clock, records its rate, initializes hardware by disabling/enabling SPE and clearing status, then registers the controller. Message preparation saves `PARA` and clears memory-enable mode. Transfers update clock and mode if needed, then loop byte-by-byte through the FIFO, writing either TX data or zero, polling until RX FIFO is non-empty, and reading/discarding RX data. Unprepare restores `PARA`.

## Dependencies
The file depends on SPI core, optional clocks, MMIO byte accessors, `readb_poll_timeout()`, PM ops, and exported symbol namespaces. Source-visible linkage exports `loongson_spi_init_controller()` and `loongson_spi_dev_pm_ops` with `EXPORT_SYMBOL_NS_GPL(..., "SPI_LOONGSON_CORE")`.

## Integration points
The public integration surface is the `SPI_LOONGSON_CORE` namespace: `loongson_spi_init_controller()` and `loongson_spi_dev_pm_ops`. It supports `SPI_MODE_X_MASK | SPI_CS_HIGH`, 4 chip selects, and bus front-end reuse.

## Risks
Transfers are byte-at-a-time PIO with a 1 ms poll timeout per byte, so long transfers can be slow and timeout behavior is per byte. `loongson_spi_set_mode()` ORs mode into the cached value, so mode cache semantics must be interpreted carefully when switching devices. Only bits-per-word divisible by 8 are accepted, but actual transfer helper writes one byte per loop.

## Test/build signals
Source-level build signals include the two namespace exports and module metadata. Runtime validation should check wrapper probe success, basic SPI mode 0-3 transfers, CS behavior, and suspend/resume register restoration.
