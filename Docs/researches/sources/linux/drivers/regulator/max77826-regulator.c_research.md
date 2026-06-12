# Research: sources/linux/drivers/regulator/max77826-regulator.c

## Purpose
This I2C driver registers MAX77826 regulators: 15 LDOs, one buck, and one buck-boost regulator, with linear voltage selection and buck voltage-transition timing.

## Important APIs/data structures
Register and regulator enums define the chip map and `MAX77826_MAX_REGULATORS`. Descriptor macros `MAX77826_LDO()` and `MAX77826_BUCK()` populate `max77826_regulators_desc[]`. `struct max77826_regulator_info` holds the regmap. `max77826_most_ops` covers common rails, while `max77826_buck_ops` adds `set_voltage_time_sel`.

## Control flow
`max77826_i2c_probe()` allocates private state, initializes an 8-bit regmap through `MAX77826_REG_DEVICE_ID`, stores client data, registers every descriptor, and finally reads/logs the device ID. `max77826_set_voltage_time_sel()` computes an upward buck voltage transition delay from selector delta and a fixed 12.5 mV/us ramp.

## Dependencies
The file depends on I2C, regmap, OF matching, platform/regulator headers, and regulator core linear helpers. It is self-contained rather than relying on an MFD parent.

## Integration points
It binds to OF compatible `maxim,max77826` and I2C ID `max77826-regulator`. Regulator child nodes are expected under `regulators`, with OF names matching `LDO1`-`LDO15`, `BUCK`, and `BUCKBOOST`.

## Risks
The device ID is read after regulators are registered, so an ID read failure unwinds probe late. LDO enable masks select only one bit in two-bit opmode fields; this assumes the hardware encoding treats that bit as the enable predicate. Buck-boost does not implement voltage-transition timing.

## Test/build signals
Build with I2C/regmap/regulator/OF support. Runtime checks include 17 registered regulators, successful `DEVICE_ID` debug read, correct enable bit behavior for LDO opmode registers, and expected buck transition delay calculation.
