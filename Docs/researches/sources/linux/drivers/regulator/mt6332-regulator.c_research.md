# Research: sources/linux/drivers/regulator/mt6332-regulator.c

## Purpose
This file implements the regulator child driver for the MediaTek MT6332 PMIC. It registers buck, boost, LDO, always-on LDO, linear LDO, and fixed-voltage rails through the regulator framework using the parent MT6397-family regmap.

## Important APIs/Data Structures
`struct mt6332_regulator_info` stores the regulator descriptor plus QI/status masks, optional active voltage-selector registers, voltage-control fields, and mode fields. Descriptor macros include `MT6332_BUCK`, `MT6332_LDO_LINEAR`, `MT6332_LDO_AO`, `MT6332_LDO`, and `MT6332_REG_FIXED`. Operation tables include buck voltage-range, LDO voltage-range, table-backed LDO, always-on table, and fixed-voltage variants.

## Control Flow
`mt6332_regulator_probe()` gets the parent MFD regmap, runs `mt6332_set_buck_vosel_reg()` to redirect descriptors to active voltage selector registers when hardware-control bits require it, reads and logs the chip ID, rejects unsupported E1 silicon (`0x10`), then registers each descriptor. Runtime status reads a QI bit when available or a separate status register otherwise. LDO mode callbacks update or read mode fields for normal and standby modes.

## Dependencies
The file depends on MT6397 MFD core, MT6332 register and regulator ID headers, regmap, regulator core, OF regulator helpers, and platform-driver support.

## Integration Points
The platform driver binds to `mt6332-regulator` and uses asynchronous probe. Regulator child nodes match descriptor `of_match` strings such as `buck-vdram`, `buck-vdvfs2`, `ldo-vauxb32`, and related rail names. Driver data points callbacks at the per-rail `mt6332_regulator_info` entry.

## Risks
The driver rejects E1 because its voltage table differs; bypassing that check risks overvoltage. Buck selector register switching mutates descriptor fields at probe time, so failures or multi-instance assumptions matter. Some rails have sparse or duplicated voltage-table entries, making selector validation important. Fixed regulators may use either QI or explicit status masks.

## Test/Build Signals
Build should include MT6332/MT6397 headers, regmap, regulator, platform, and OF support. Probe tests should exercise chip-ID read failure, E1 rejection, buck control switching, all descriptor registrations, LDO mode set/get, status using QI and status registers, and always-on LDO behavior without enable callbacks.
