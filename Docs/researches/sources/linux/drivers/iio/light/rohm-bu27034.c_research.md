# Research: sources/linux/drivers/iio/light/rohm-bu27034.c

## Purpose
This file implements the ROHM BU27034ANUC ambient light sensor as an I2C IIO driver. It exposes a processed illuminance channel and two raw intensity data channels, supports direct reads, selectable gain and integration time, and a software-buffered sampling mode even though the chip has no data-ready interrupt.

## Important APIs/data structures
The central state is `struct bu27034_data`, holding the regmap, device pointer, mutex, `struct iio_gts` gain/time-scale helper state, buffer thread pointer, raw samples, and scan payload. The channel table `bu27034_channels` defines `IIO_LIGHT`, two `IIO_INTENSITY` channels, and a soft timestamp. Gain and timing options are represented by `bu27034_gains`, `bu27034_itimes`, and the imported IIO GTS helper namespace. `bu27034_regmap` marks system-control, mode-control, and data registers as volatile and protects read-only data/manufacturer registers.

## Control flow
`bu27034_probe()` creates the regmap, allocates the IIO device, enables the `vdd` regulator, checks the part ID, initializes GTS tables, fills IIO metadata, initializes the chip, installs a kfifo buffer, and registers the device. Direct reads route through `bu27034_read_raw()`, which handles raw data, scale, hardware gain, integration time, and computed millilux. Scale writes use `bu27034_set_scale()`, which coordinates gain and integration-time changes so the requested scale remains representable. Single conversions enable measurement, wait for valid data, read the two 16-bit channels, optionally compute lux, then disable measurement. Buffered capture starts `bu27034_buffer_thread()`, which polls the VALID bit slightly before the expected sample time, reads samples, computes millilux when requested, and pushes scans with timestamps until disabled.

## Dependencies
The driver depends on I2C, regmap, regulators, IIO core, IIO buffers, kfifo buffering, and `iio-gts-helper`. It also uses kernel bitfield helpers, cleanup helpers, mutexes, and little-endian sample storage.

## Integration points
It binds through OF compatible `rohm,bu27034anuc` and registers an I2C driver named `bu27034-als`. User space sees IIO direct-mode attributes for raw, scale, hardware gain, and integration time, plus software-buffer support with restricted scan masks pairing the computed ALS channel with DATA1 or DATA0/DATA1.

## Risks
The buffer path relies on polling because there is no hardware interrupt, so scheduling latency can miss samples or skew timestamps. Scale changes are coupled to gain and integration time, making invalid or saturated combinations a risk. Lux calculation uses fixed-point coefficients and must avoid overflow and precision loss. Measurement enable/disable and gain/time updates must remain mutex-protected to avoid inconsistent samples.

## Test/build signals
Compile signals include `module_i2c_driver(bu27034_i2c_driver)`, `MODULE_IMPORT_NS("IIO_GTS_HELPER")`, and GPL module metadata. Runtime smoke tests should cover part-ID probing, regulator availability, direct raw/scale/time reads and writes, buffer enable/disable, and scan-mask combinations.
