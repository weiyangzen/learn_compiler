# Research: sources/linux/drivers/regulator/max77838-regulator.c

## Purpose
This I2C driver exposes the MAX77838 PMIC regulator block as four LDO regulators and one buck regulator, with voltage selection and active discharge support.

## Important APIs/data structures
`enum max77838_registers` defines the small register map from device ID through buck VOUT. `enum max77838_regulators` indexes four LDOs and the buck. `MAX77838_LDO()` and `MAX77838_BUCK_DESC` build `max77838_regulators_desc[]`; all descriptors share `max77838_regulator_ops`.

## Control flow
`max77838_i2c_probe()` allocates private state, creates the regmap, fills the regulator config with device, regmap, and driver data, registers all five descriptors, then reads/logs `MAX77838_REG_DEVICE_ID`.

## Dependencies
The driver depends on I2C, regmap, OF matching, and regulator core helpers for enable, voltage select, and active discharge.

## Integration points
It binds via OF compatible `maxim,max77838` and I2C ID `max77838-regulator`. Regulator nodes are matched under `regulators` using lowercase names `ldo1`-`ldo4` and `buck`.

## Risks
Like MAX77826, device ID validation happens after regulator registration. Active discharge bits share the same config registers as voltage selection for LDOs and buck configuration for the buck, so mask correctness is important. There is no current-limit or ramp-delay support in this file.

## Test/build signals
Build with I2C/regmap/regulator support. Runtime validation should confirm five regulators register, device ID can be read, active-discharge bits toggle without altering voltage selectors, and voltage ranges match the 600 mV LDO and 500 mV buck bases.
