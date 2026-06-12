# Research: sources/linux/drivers/regulator/hi655x-regulator.c

## Purpose
This driver registers selected regulators from HiSilicon Hi655x PMICs. It supports table-based and linear LDO voltage control, using separate enable, disable, and status registers rather than the simple single-register enable model.

## Important APIs/Data Structures
`struct hi655x_regulator` stores `disable_reg`, `status_reg`, and a `struct regulator_desc`. Macros `HI655X_LDO()` and `HI655X_LDO_LINEAR()` create descriptors for table-backed LDO7, LDO10, LDO19, LDO22 and linear LDO2, LDO13, LDO14, LDO15, LDO17, LDO21. Local ops are `hi655x_regulator_ops` and `hi655x_ldo_linear_ops`.

## Control Flow
Probe obtains `struct hi655x_pmic` from the parent, sets common config fields, and registers every descriptor. Enables use `regulator_enable_regmap()` against the descriptor enable register. Disable writes the enable mask to the chip-specific disable register. `is_enabled()` reads a separate status register and masks the enable bit.

## Dependencies
The driver depends on `linux/mfd/hi655x-pmic.h`, `HI655X_BUS_ADDR()`, parent regmap setup, platform ID `"hi655x-regulator"`, and regulator OF parsing under `"regulators"`.

## Integration Points
It is a child of the Hi655x PMIC MFD and relies on that parent for register address translation and regmap access. Regulator consumers see standard voltage selector operations.

## Risks
`hi655x_is_enabled()` ignores `regmap_read()` errors and may report disabled on bus failure. The enum lists many possible LDO IDs, but only ten descriptors are present. Disable semantics differ from enable semantics, so generic assumptions about `enable_reg` are insufficient.

## Test/Build Signals
Build should catch missing MFD definitions and descriptor initializers. Runtime testing should verify separate enable/disable/status registers per rail, correct voltage table ordering, valid linear selector ranges, and successful registration under the parent PMIC.
