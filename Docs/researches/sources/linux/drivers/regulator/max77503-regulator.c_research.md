# Research: sources/linux/drivers/regulator/max77503-regulator.c

## Purpose
This compact I2C driver exposes the ADI/MAX77503 buck converter as one programmable voltage regulator with current limit, active discharge, and soft-start controls.

## Important APIs/data structures
`max77503_regulators_desc` is the central descriptor. It uses `MAX77503_REG_CFG` for enable, current-limit, soft-start, and active-discharge bits, and `MAX77503_REG_VOUT` for voltage selection. `max77503_buck_ranges[]` defines a linear range starting at 800 mV with 50 mV steps, and `max77503_current_limit_table[]` maps the one-bit current limit to 500 mA or 2 A.

## Control flow
`max77503_regulator_probe()` initializes a small 8-bit I2C regmap, attaches the device OF node to the regulator config, and registers the single descriptor with `devm_regulator_register()`.

## Dependencies
The file depends on I2C, regmap, regulator core regmap helpers, and OF regulator integration through the descriptor's node/config.

## Integration points
It binds through OF compatible `adi,max77503` and I2C ID `max77503`. Consumers interact through the standard regulator API for voltage, enable state, current limit, active discharge, and soft start.

## Risks
The descriptor does not name a supply, so board-level supply linkage must rely on surrounding DT/regulator constraints if needed. The regmap max register is `0x2` while only registers `0x00` and `0x01` are described here, so future register access should be checked against the device datasheet.

## Test/build signals
Build with I2C/regmap/regulator enabled. Runtime signals are a successful regmap init, one registered regulator named `max77503`, voltage selection changes on `REG_VOUT`, and current-limit/soft-start bit updates in `REG_CFG`.
