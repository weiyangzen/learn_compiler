# Research: sources/linux/drivers/regulator/mt6323-regulator.c

## Purpose
This file implements the regulator child driver for the MediaTek MT6323 PMIC. It registers buck, LDO, and fixed-voltage rails backed by a parent MT6397-family MFD regmap.

## Important APIs/Data Structures
`struct mt6323_regulator_info` wraps `regulator_desc` with QI status masks, optional hardware-control voltage selector registers, and LDO mode registers. Macros `MT6323_BUCK`, `MT6323_LDO`, and `MT6323_REG_FIXED` build the descriptor table. Linear buck ranges and LDO voltage tables describe supported voltages. Operation tables `mt6323_volt_range_ops`, `mt6323_volt_table_ops`, and `mt6323_volt_fixed_ops` combine generic regmap helpers with MT6323 status and LDO mode callbacks.

## Control Flow
`mt6323_regulator_probe()` obtains the parent `mt6397_chip`, calls `mt6323_set_buck_vosel_reg()` to switch buck descriptors to active voltage-selector registers when hardware control mode is active, reads/logs the chip ID, then registers all `MT6323_MAX_REGULATOR` descriptors. Runtime status reads the enable register and QI bit. LDO mode callbacks update or read per-regulator mode bits when a mode mask exists.

## Dependencies
The file depends on the MT6397 MFD core, MT6323 register definitions, regulator framework, regmap, OF regulator helpers, and platform driver support.

## Integration Points
It binds platform ID `mt6323-regulator` and uses the parent MFD's regmap. Descriptor `of_match` strings map regulator child nodes to rails. The probe path passes each `mt6323_regulator_info` as `config.driver_data` for status and mode callbacks.

## Risks
The buck voltage-selector register can change depending on hardware control bits, so probe must run before consumers rely on selectors. `mt6323_ldo_get_mode()` shifts the masked mode value twice, which may be intentional for mask layout or may hide a selector decoding bug. Some fixed regulators carry mode callbacks while others have no mode mask and return `-EINVAL` if mode is requested. Unknown chip revisions are logged but not rejected.

## Test/Build Signals
Build should include MT6397 MFD, MT6323 register headers, regmap, regulator, and OF support. Probe tests should cover buck control register reads, chip-ID read failure, all regulator registrations, LDO mode set/get with and without mode masks, fixed regulator behavior, and descriptor `vsel_reg` switching.
