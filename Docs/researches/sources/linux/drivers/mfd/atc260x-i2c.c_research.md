# Research: sources/linux/drivers/mfd/atc260x-i2c.c

## Purpose
Implements the I2C transport for ATC260x PMICs. It allocates parent state, lets the common core choose variant configuration, creates the I2C regmap, and enters the common probe path.

## Important APIs/Data Structures
- `atc260x_i2c_probe()` owns allocation, IRQ assignment, match-device call, regmap init, and core probe delegation.
- OF match table maps `actions,atc2603c` and `actions,atc2609a` to variant IDs.
- `struct regmap_config regmap_cfg` is filled by `atc260x_match_device()` before `devm_regmap_init_i2c()`.

## Control Flow
Probe allocates `struct atc260x`, stores the device and client IRQ, calls the core matcher to fill transport-independent metadata and regmap options, stores client data, initializes the regmap on I2C, and calls `atc260x_device_probe()`.

## Dependencies
Depends on I2C, OF matching, regmap I2C, ATC260x core exports, and the MFD child infrastructure used by the core.

## Integration Points
This is the only bus glue in this subset for ATC260x. It supplies the regmap and IRQ that the common core uses to register children and regmap IRQs.

## Risks
The local regmap config must be fully initialized by the core matcher; adding a variant without filling all fields can create undefined regmap behavior. Missing OF match data returns `-ENODEV`.

## Test/Build Signals
Build with ATC260x I2C support. Runtime signals include variant match, successful 16-bit regmap access, core revision log, IRQ-chip registration, and child device creation.
