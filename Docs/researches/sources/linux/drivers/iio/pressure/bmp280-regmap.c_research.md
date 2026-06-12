# Research: sources/linux/drivers/iio/pressure/bmp280-regmap.c

## Purpose
This file defines register access policies for BMP180, BMP280, BME280, BMP380, and BMP580 variants. It tells regmap which registers are writable, volatile, cacheable, and within range for each chip family.

## Important APIs/Data Structures
- Writable and volatile predicates such as `bmp180_is_writeable_reg()`, `bmp280_is_volatile_reg()`, `bme280_is_volatile_reg()`, `bmp380_is_writeable_reg()`, and `bmp580_is_volatile_reg()`.
- Exported `struct regmap_config` instances: `bmp180_regmap_config`, `bmp280_regmap_config`, `bme280_regmap_config`, `bmp380_regmap_config`, and `bmp580_regmap_config`.
- All configs use 8-bit register and value widths with `REGCACHE_RBTREE`.

## Control Flow
There is no sensor runtime flow here beyond regmap callbacks. When bus wrappers or the core read/write registers, regmap invokes these predicates to decide whether accesses are allowed, cached, or treated as volatile.

## Dependencies
- Regmap, device, module infrastructure, and register definitions from `bmp280.h`.
- Exports configs in namespace `IIO_BMP280`.

## Integration Points
- Referenced by chip descriptors in `bmp280-core.c`.
- Used by `bmp280-i2c.c` and `bmp280-spi.c` when creating regmaps.
- Cache behavior directly affects calibration, data registers, status polling, FIFO, NVM, and configuration writes.

## Risks
- Missing a volatile data/status register can produce stale measurements or status polling failures.
- Marking writable registers too narrowly can block valid chip configuration; too broadly can permit accidental writes.
- New chip-family registers in the header/core must be mirrored here.

## Test/Build Signals
- Build/link validates exported regmap config symbols.
- Runtime testing should cover calibration cache reads, repeated data reads, status polling, reset/config writes, and BMP580 NVM accesses.
- Regmap debugfs or tracepoints can reveal incorrect cache/volatile behavior.
