# Research: sources/linux/drivers/iio/pressure/bmp280-core.c

## Purpose
This file is the shared Bosch BMP/BME pressure sensor core for BMP085/BMP180/BMP280/BME280/BMP380/BMP580 families. It handles IIO channel definitions, calibration reading, compensation math, runtime configuration, triggered buffers, optional data-ready IRQs, regulators, reset GPIO, runtime PM, and chip-family dispatch.

## Important APIs/Data Structures
- `struct bmp280_data` and `struct bmp280_chip_info` are defined in `bmp280.h` and drive almost all polymorphism.
- Channel arrays cover pressure/temp, optional humidity, and timestamps for BMP280/BME280/BMP380/BMP580 variants.
- Per-family helpers implement calibration and compensation: BMP180, BMP280/BME280, BMP380, and BMP580 paths.
- `bmp280_info` exposes `read_raw`, `write_raw`, and `read_avail` for processed/raw data, oversampling, sampling frequency, and low-pass filter settings.
- Exported chip descriptors include `bmp085_chip_info`, `bmp180_chip_info`, `bmp280_chip_info`, `bme280_chip_info`, `bmp380_chip_info`, and `bmp580_chip_info`.
- `bmp280_common_probe()` is the exported entry point used by I2C and SPI wrappers.

## Control Flow
Bus wrappers create a regmap and pass chip info to `bmp280_common_probe()`. The common probe enables regulators, handles optional reset GPIO, reads/verifies chip ID, runs chip-specific preinit/configuration, reads calibration coefficients, sets up triggered buffers, optionally configures a data-ready trigger, places the chip in sleep, enables runtime PM, and registers the IIO device. Direct reads resume the device, force a measurement, wait for conversion, read/compensate the requested channel, then autosuspend. Writes update oversampling, ODR, or IIR settings and roll back local state if chip reconfiguration fails. Trigger handlers burst-read data and push timestamped scan records.

## Dependencies
- Regmap supplied by transport wrappers, regulators `vddd`/`vdda`, optional reset GPIO, IIO core/buffers/triggers, IRQs, runtime PM, nvmem for BMP580, and math/bitfield helpers.
- Uses exported regmap configs from `bmp280-regmap.c` and declarations from `bmp280.h`.
- Exports symbols in namespace `IIO_BMP280`.

## Integration Points
- Called by `bmp280-i2c.c` and `bmp280-spi.c`.
- Kconfig builds this into the composite `bmp280` module with `bmp280-regmap.o`.
- Optional IRQ trigger setup supports BMP085 EOC and BMP380/BMP580 data-ready interrupts.
- BMP580 exposes a small nvmem provider for user calibration/storage rows.

## Risks
- Large chip-family dispatch increases risk that a common write/read path does not apply to a specific variant.
- Compensation math is datasheet-sensitive; integer overflow, sign extension, endianness, and skipped sentinel values are critical.
- Runtime PM and buffer preenable/postdisable mode transitions must keep the chip powered and in the expected mode.
- Chip ID mismatches only warn after exhausting known IDs, so incompatible devices may continue until later failures.
- BMP580 ODR/OSR compatibility can fail after requested settings and updates internal oversampling from effective OSR.

## Test/Build Signals
- Build requires `CONFIG_BMP280`, `REGMAP`, IIO buffers/triggers, and at least one transport.
- Compile/link should validate exported chip descriptors and PM ops for both I2C and SPI modules.
- Runtime tests should cover direct raw/processed reads, oversampling writes and availability, buffered capture, suspend/resume, regulator/reset handling, and IRQ-triggered capture where hardware supports it.
