# Research: sources/linux/drivers/regulator/max8925-regulator.c

## Purpose
This platform driver exposes the MAX8925 PMIC regulator subdevices, including SDV regulators with DVM support and LDO regulators with sequence/enable control.

## Important APIs/data structures
`struct max8925_regulator_info` stores each descriptor plus register/bit locations for voltage, enable, and DVM control. `max8925_regulator_info[]` is built with `MAX8925_SDV()` and `MAX8925_LDO()` macros. `max8925_regulator_sdv_ops` adds DVM voltage and enable/disable callbacks; `max8925_regulator_ldo_ops` covers normal LDO operations.

## Control flow
`max8925_regulator_probe()` retrieves the parent `max8925_chip`, selects the regulator info by platform ID, fills a regulator config with parent regmap and init data, and registers the descriptor. Voltage/enable callbacks update the appropriate register fields through the parent chip accessors.

## Dependencies
The driver depends on the MAX8925 MFD parent, platform device IDs, parent register access helpers, and regulator framework.

## Integration points
It binds as platform driver `max8925-regulator`; each platform child represents one regulator ID. It uses platform data from the child for regulator constraints and the parent regmap for hardware access.

## Risks
DVM controls are specific to SD regulators and require correct bit positions. LDO sequence bits must be set for I2C-controlled enable, otherwise regulator core operations may not reflect hardware behavior. Since each child probes one regulator, platform ID mismatches lead directly to wrong descriptor selection.

## Test/build signals
Build with MAX8925 MFD and regulator support. Runtime checks include successful child-device registration by ID, SD DVM voltage programming, LDO enable/disable via sequence bits, and correct parent regmap writes.
