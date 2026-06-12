# Research: sources/linux/drivers/mfd/bq257xx.c

## Purpose
Implements the TI BQ25703A/BQ257xx charger MFD parent. It creates a little-endian 16-bit regmap over I2C and registers regulator and charger children.

## Important APIs/Data Structures
- `bq25703_regmap_config` uses 8-bit register addresses, 16-bit values, MAPLE cache, little-endian value formatting, and access tables.
- `bq25703_writeable_regs` marks the charger status through manufacturer/device ID range as read-only.
- `bq25703_volatile_regs` marks charge option/input current and status/ADC ranges as volatile.
- `cells[]` registers `bq257xx-regulator` and `bq257xx-charger`.
- `struct bq257xx_device` stores the I2C client and regmap for children.

## Control Flow
Probe allocates parent state, stores the client, initializes the I2C regmap with BQ25703A access rules, sets client data, and registers the two MFD children. Matching is by `ti,bq25703a` or `bq25703a`.

## Dependencies
Depends on I2C, regmap I2C, MFD core, and BQ257xx register definitions.

## Integration Points
The charger and regulator child drivers share the parent `bq257xx_device` and regmap. The access table protects status and identification registers from writes by children.

## Risks
There is no explicit chip ID validation in the parent, so incorrect compatible strings are caught only by child behavior or regmap errors. The current regmap is BQ25703-specific; adding variants may require different ranges or endian handling.

## Test/Build Signals
Build with BQ257xx MFD and children. Runtime checks include regmap 16-bit little-endian reads/writes, child registration, charger status reads, and rejection of writes to read-only ID/status ranges.
