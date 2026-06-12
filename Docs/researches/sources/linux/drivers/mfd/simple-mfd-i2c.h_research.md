# Research: sources/linux/drivers/mfd/simple-mfd-i2c.h

## Purpose

This header defines the match-data structure shared by the simple I2C MFD driver and any local declarations that need to describe a simple multi-function device.

## Important APIs/Data Structures

- `struct simple_mfd_data` is the key contract.
- `regmap_config` points to an optional chip-specific register format.
- `mfd_cell` points to an optional fixed child-device array.
- `mfd_cell_size` carries the number of fixed cells.

## Control Flow

The header contains no executable control flow. Its fields are consumed by `simple_mfd_i2c_probe()`, which chooses a default regmap when `regmap_config` is NULL and chooses Device Tree child population when `mfd_cell` is NULL.

## Dependencies

The header depends on `<linux/mfd/core.h>` for `struct mfd_cell` and `<linux/regmap.h>` for `struct regmap_config`. The include guard prevents duplicate definition in the simple MFD translation unit.

## Integration Points

Compatible table entries in `simple-mfd-i2c.c` store pointers to `struct simple_mfd_data`. The structure lets future simple devices add fixed cells or non-default register widths without changing the probe algorithm.

## Risks

The structure does not encode ownership or lifetime, so pointed-to regmap configs and MFD cell arrays must be static or otherwise live for the driver's lifetime. `mfd_cell_size` must match the array exactly, because the probe path passes it directly to `devm_mfd_add_devices()`.

## Test/Build Signals

Build signals are primarily type checking in `simple-mfd-i2c.c`. Review and runtime signals include valid static storage for all pointers, correct `ARRAY_SIZE()` usage for `mfd_cell_size`, and successful child registration for every compatible that supplies this match data.
