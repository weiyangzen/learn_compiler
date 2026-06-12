# Research: sources/linux/drivers/regulator/mt6357-regulator.c

## Purpose
This file implements the regulator child driver for the MediaTek MT6357 PMIC. It registers buck regulators, table-backed LDOs, linear-range LDOs, and fixed-voltage rails using a parent MT6397-family MFD regmap.

## Important APIs/Data Structures
`struct mt6357_regulator_info` wraps a `regulator_desc` with status register and mask data. Macros `MT6357_BUCK`, `MT6357_LDO`, `MT6357_LDO1`, and `MT6357_REG_FIXED` construct the descriptor table. Multiple voltage tables and linear ranges describe LDO and buck selector spaces. Operation tables include `mt6357_volt_range_ops`, `mt6357_volt_table_ops`, and `mt6357_volt_fixed_ops`. `mt6357_get_buck_voltage_sel()` provides a custom buck selector reader.

## Control Flow
`mt6357_regulator_probe()` inherits the parent OF node, iterates through `mt6357_regulators[]`, and registers each descriptor with the parent regmap and per-regulator driver data. Runtime operations mostly use generic regmap enable/voltage helpers. Buck selector reads and status reporting use MT6357-specific registers and masks stored in `mt6357_regulator_info`.

## Dependencies
The driver depends on MT6397 MFD core, MT6357 register and regulator ID headers, regulator core, regmap, platform device support, and OF regulator helpers.

## Integration Points
It binds platform ID `mt6357-regulator`. `device_set_of_node_from_dev()` connects the child regulator device to the parent device's OF node so descriptor `of_match` strings can resolve regulator children. The parent PMIC supplies the shared regmap.

## Risks
The driver assumes the parent device is an MT6357-compatible MFD with the expected register map. Voltage table selectors for many LDOs are sparse or rail-specific, so descriptor/table alignment is critical. The custom buck selector and status paths bypass some generic assumptions and require hardware-specific validation.

## Test/Build Signals
Build tests should cover MT6357 register headers, MT6397 MFD, regulator, regmap, platform, and OF support. Runtime tests should verify all rail registrations, DT matching via inherited OF node, buck selector reads, fixed-voltage rails, table-backed LDO voltage mapping, and status register decoding.
