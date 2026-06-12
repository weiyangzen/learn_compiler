# Research: sources/linux/drivers/iio/magnetometer/bmc150_magn.c

## Purpose
This file is the shared IIO core driver for Bosch BMC150/BMC156/BMM150 magnetometers. It handles chip initialization, compensation, power management, sampling/oversampling controls, raw reads, triggered buffers, and optional data-ready triggers independent of I2C or SPI transport.

## Important APIs/Data Structures
`struct bmc150_magn_data` stores device, mutex, regmap, regulators, orientation, scan buffer, optional trigger, maximum ODR, and IRQ. `struct bmc150_magn_trim_regs` mirrors calibration registers used by compensation functions. Public core exports are `bmc150_magn_regmap_config`, `bmc150_magn_pm_ops`, `bmc150_magn_probe()`, and `bmc150_magn_remove()`.

## Control Flow
Bus wrappers pass a regmap and IRQ into `bmc150_magn_probe()`. The core obtains regulators and mount matrix, powers up, validates chip ID, programs the default preset, creates an optional data-ready trigger, configures a triggered buffer, enables runtime autosuspend, and registers IIO. Direct raw reads resume power, read raw X/Y/Z/RHALL plus trim registers, compensate axes, then autosuspend. Buffer callbacks hold power while enabled, and the trigger handler pushes compensated X/Y/Z data.

## Dependencies
The core depends on regmap, regulators `vdd`/`vddio`, IIO buffers/triggers, runtime PM, mount matrix properties, and the bus wrappers for transport-specific regmap initialization.

## Integration Points
It exports namespaced symbols under `IIO_BMC150_MAGN` for `bmc150_magn_i2c.c` and `bmc150_magn_spi.c`. IIO exposes magnetic X/Y/Z raw data, shared scale/sampling frequency, per-axis oversampling ratio, sampling-frequency availability, mount matrix, and optional data-ready trigger.

## Risks
Compensation is sensitive to packed trim-register layout and overflow sentinel handling. ODR validity depends on oversampling-derived `max_odr`, so write ordering matters. The custom trigger allocation and manual IRQ/free paths are less devm-managed than much of probe and must remain balanced.

## Test/Build Signals
Build with `CONFIG_BMC150_MAGN` through I2C or SPI wrappers. Runtime tests should validate chip ID `0x32`, compensated reads, ODR and oversampling writes, max-ODR restrictions, data-ready IRQ trigger, buffered capture, mount matrix, and runtime/system suspend paths.
