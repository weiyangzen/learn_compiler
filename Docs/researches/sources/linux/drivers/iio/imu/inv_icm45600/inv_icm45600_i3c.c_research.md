# Research: sources/linux/drivers/iio/imu/inv_icm45600/inv_icm45600_i3c.c

## Purpose
This file is the I3C transport module for ICM-456xx devices. It matches I3C device IDs, reads WHOAMI over I3C, maps the part to chip info, and calls the shared core probe without reset.

## Important APIs/data structures
- `inv_icm45600_i3c_probe()` is the I3C probe entry point.
- `inv_icm45600_i3c_ids[]` lists I3C manufacturer/part extra-info matches.
- `i3c_chip_info[]` is the local table used to match WHOAMI to exported chip descriptions.
- `inv_icm45600_regmap_config` defines 8-bit I3C transport regmap access.

## Control flow
Probe initializes `devm_regmap_init_i3c()`, reads `INV_ICM45600_REG_WHOAMI`, linearly searches all supported chip-info records, errors if no WHOAMI matches, and calls `inv_icm45600_core_probe()` with reset disabled and no bus setup callback.

## Dependencies
It depends on the I3C device/master APIs, regmap I3C, module device tables, and `inv_icm45600.h` exports. PM integration uses `pm_sleep_ptr(&inv_icm45600_pm_ops)`.

## Integration points
The common core owns actual device setup after this file identifies the chip. The I3C transport imports the `IIO_ICM45600` namespace for chip info and core probe symbols.

## Risks
WHOAMI matching is performed before core probe, so a transient read failure prevents all further setup. The file only recognizes parts listed in `i3c_chip_info[]`; new chip-info exports must be added here too. Reset is disabled for I3C, so stale device state must be handled by core setup without reset assumptions.

## Test/build signals
Build signals include `REGMAP_I3C` and I3C driver compilation. Runtime signals include successful part-id read, correct chip-info selection, core probe success, and IIO device registration on supported I3C targets.
