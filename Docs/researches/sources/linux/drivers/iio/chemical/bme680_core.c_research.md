# Research: sources/linux/drivers/iio/chemical/bme680_core.c

## Purpose
This shared core implements the Bosch BME680 IIO driver for temperature, pressure, humidity, and gas resistance. It handles calibration extraction, Bosch compensation formulas, forced-mode measurements, gas heater setup, direct reads, triggered buffers, regulator enable, and runtime PM.

## Important APIs/data structures
`struct bme680_calib` stores all calibration coefficients. `struct bme680_data` stores the regmap, calibration, mutex, oversampling settings, gas heater settings, scan buffer, and reusable aligned buffers. `bme680_channels[]` defines temp, pressure, humidity, gas resistance, timestamp, and output current channels. The exported `bme680_regmap_config`, `bme680_core_probe()`, and `bme680_dev_pm_ops` are used by bus wrappers.

## Control flow
Core probe allocates the IIO device, enables `vdd` and `vddio`, resets the chip, verifies chip ID, reads calibration ranges, applies default oversampling and gas-heater config, sets up a triggered buffer, enables runtime PM, and registers IIO. Direct reads resume the device, set forced mode, wait for end-of-conversion, then read/compensate the requested channel. Triggered reads perform one forced conversion, burst-read measurement registers, compensate all four scan channels, and push a timestamped sample. Runtime suspend sets sleep mode; resume reapplies chip and gas configuration.

## Dependencies
The core depends on regmap, regulators, runtime PM, IIO buffers and triggered buffers, unaligned endian helpers, bitfield/math helpers, mutexes, and the BME680 header contract.

## Integration points
`bme680_i2c.c` and `bme680_spi.c` provide regmaps and call `bme680_core_probe()`. Userspace gets direct attributes for processed/raw/scale/oversampling and a full four-channel scan mask for buffered sampling.

## Risks
Compensation formulas rely on valid calibration; the code retries calibration if `par_t2` is zero. Forced-mode timing includes heater duration and can return busy/no-data errors. Gas readings require heater stabilization. Runtime PM resume must reapply configuration because registers may not retain desired state.

## Test/build signals
Build with `CONFIG_BME680` plus at least one transport. Runtime checks include regulator enable, reset/chip ID, calibration parsing, oversampling available and writes, direct processed/raw reads, gas heater current write, triggered buffer samples with all channels, autosuspend/resume, and error paths for skipped or incomplete measurements.
