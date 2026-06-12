# Research: sources/linux/drivers/mfd/smpro-core.c

## Purpose

This file is the Ampere Altra SMPro I2C MFD core driver. It creates a custom 8-bit register, 16-bit value regmap, verifies the manufacturer ID, and registers hardware monitor, error monitor, and miscellaneous child devices.

## Important APIs/Data Structures

- `smpro_core_write()` and `smpro_core_read()` implement the custom I2C transaction protocol used by regmap.
- `smpro_regmap_bus` defines big-endian value formatting and the custom read/write hooks.
- `smpro_core_readable_noinc_reg()` marks error-data registers that require no-increment reads.
- `smpro_regmap_config` configures 8-bit registers and 16-bit values.
- `smpro_devs[]` lists `"smpro-hwmon"`, `"smpro-errmon"`, and `"smpro-misc"` cells.

## Control Flow

Probe obtains the match-data regmap config, initializes regmap over the custom bus, reads `MANUFACTURER_ID_REG`, and rejects the device unless it returns `AMPERE_MANUFACTURER_ID`. On success it registers the three MFD cells with `devm_mfd_add_devices()`.

## Dependencies

The file depends on I2C transfers, regmap custom buses, OF match data, and MFD core. It uses direct `i2c_master_send()` for writes and a two-message `i2c_transfer()` for reads, where the first write sends register and desired value size.

## Integration Points

The `"ampere,smpro"` compatible supplies `smpro_regmap_config` to probe. Child drivers bind by the MFD cell names and use the parent regmap for SMPro telemetry, error, and miscellaneous functions.

## Risks

The custom read path assumes register sizes and value sizes match the regmap configuration; unexpected callers get `-EINVAL` only indirectly through regmap constraints. Probe rejects any manufacturer mismatch, so endian or bus-protocol mistakes look like absent hardware. No explicit interrupt handling exists in this core file.

## Test/Build Signals

Build signals include successful compilation of the custom regmap bus and MFD cells. Runtime tests should verify manufacturer ID reads, no-increment reads on error-data registers, child creation, and error propagation when I2C returns short transfers.
