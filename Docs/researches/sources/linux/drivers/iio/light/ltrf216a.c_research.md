# Research: sources/linux/drivers/iio/light/ltrf216a.c

## Purpose
This file implements an IIO driver for Lite-On LTRF216A and LTR308 ambient light sensors. It provides raw ALS counts, processed lux, configurable integration time, runtime PM, and variant-specific handling for optional clear-data registers and lux multipliers.

## Important APIs and Data Structures
`struct ltr_chip_info` records whether clear-data registers exist and which lux multiplier applies. `struct ltrf216a_data` stores regmap, client, chip info, cached integration time, conversion factor, gain factor, and a mutex that also protects integration-time stability during processed lux reads.

The IIO interface has one `IIO_LIGHT` channel with raw, processed, integration-time, and available integration-time attributes. Regmap callbacks dynamically decide readable/volatile status for clear-data registers based on matched chip info.

## Control Flow
Probe allocates the IIO device, initializes regmap, stores client data, obtains match data, initializes the mutex, sets direct-mode metadata, marks runtime PM active, issues a best-effort reset, reinitializes the regmap cache, enables the sensor, registers a cleanup action, enables runtime PM autosuspend, seeds cached defaults, and registers IIO.

Raw reads resume runtime PM, lock, poll `MAIN_STATUS` for data-ready, read a 24-bit ALS data value, unlock, and autosuspend. Processed reads lock and call `ltrf216a_get_lux()`, which resumes runtime PM, reads green/ALS data, autosuspends, multiplies by the variant lux multiplier and window factor, and returns a fractional value divided by gain and integration factors. Integration time writes validate `val == 0`, update `ALS_MEAS_RES`, and refresh cached factors.

Runtime suspend disables the sensor and puts regmap into cache-only mode. Runtime resume exits cache-only mode, marks the cache dirty, syncs, and enables the sensor.

## Dependencies
The driver uses I2C, regmap with custom readable/writable/volatile/precious callbacks, runtime PM, regcache, mutexes, polling helpers, delay helpers, unaligned little-endian access, and the IIO core.

## Integration Points
It binds via I2C ids `"ltr308"` and `"ltrf216a"` and OF compatibles `"liteon,ltr308"`, `"liteon,ltrf216a"`, and `"ltr,ltrf216a"`. Userspace integration is the single light IIO channel with raw, processed, integration-time, and available lists.

## Risks
`ltrf216a_get_lux()` returns early on read failure without calling `ltrf216a_set_power_state(..., false)`, so runtime PM usage can leak after some errors. Regmap locking is disabled and correctness relies on the driver's own mutex discipline. The initial enable sleeps for the maximum integration cycle regardless of current configured integration time.

## Test/Build Signals
Build coverage comes from `module_i2c_driver(ltrf216a_driver)` and runtime PM ops. Runtime tests should cover both variant match-data paths, clear-data register visibility, raw and processed reads, integration-time writes, autosuspend/resume cache sync, and error handling during data polling.
