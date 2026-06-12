# Research: sources/linux/drivers/regulator/mt6331-regulator.c

## Purpose
This file implements the regulator child driver for the MediaTek MT6331 PMIC. It exposes buck, LDO, always-on LDO, and fixed-voltage rails through a parent MT6397-family MFD regmap.

## Important APIs/Data Structures
`struct mt6331_regulator_info` stores descriptor data plus QI/status, voltage-selector control, mode, and status fields. Macros `MT6331_BUCK`, `MT6331_LDO_AO`, `MT6331_LDO_S`, `MT6331_LDO`, and `MT6331_REG_FIXED` build the descriptor table. Linear buck ranges and multiple LDO voltage tables describe rail capabilities. Operation tables distinguish voltage-range, table-backed, always-on, fixed, no-mode-status, and no-QI variants.

## Control Flow
`mt6331_regulator_probe()` obtains the parent `mt6397_chip`, calls `mt6331_set_buck_vosel_reg()` to choose active buck voltage selector registers, reads the hardware chip ID, rejects unsupported E1 silicon (`0x10`), then registers all `MT6331_ID_VREG_MAX` descriptors. Runtime status callbacks read either QI or explicit status bits. LDO mode callbacks map normal/standby to PMIC mode bits.

## Dependencies
The driver depends on MT6397 MFD core, MT6331 register and regulator ID headers, regmap, platform driver support, regulator framework, and OF regulator helpers.

## Integration Points
It binds platform ID `mt6331-regulator`. The parent MFD supplies the regmap and chip context. Descriptor `of_match` names connect DT regulator nodes to regulator descriptors, and each callback receives `mt6331_regulator_info` through `config.driver_data`.

## Risks
Unsupported E1 silicon is refused because voltage tables differ and misinterpretation could overvolt consumers. Buck selector register switching depends on hardware-control bits, and a failed read aborts probe. Several ops variants omit mode or QI handling for specific rails, so descriptor selection must match rail capabilities exactly.

## Test/Build Signals
Build tests should include MT6331 and MT6397 headers, regmap, regulator, OF, and platform driver support. Probe tests should cover buck-control read failure, chip-ID failure, E1 rejection, successful registration of all rails, status paths with QI versus status registers, and LDO mode transitions.
