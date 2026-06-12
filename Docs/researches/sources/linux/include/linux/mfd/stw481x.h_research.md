# Research: sources/linux/include/linux/mfd/stw481x.h

## Purpose
This header defines STw481x PMIC configuration registers and the shared I2C/regmap-backed device object.

## Important APIs and Data Structures
The dominant symbol family is `STW_CONF1` across 51 lines. Representative macros/constants: `MFD_STW481X_H`, `STW_CONF1`, `STW_CONF1_PDN_VMMC`, `STW_CONF1_VMMC_MASK`, `STW_CONF1_VMMC_1_8V`, `STW_CONF1_VMMC_2_85V`, `STW_CONF1_VMMC_3V`, `STW_CONF1_VMMC_1_85V`, `STW_CONF1_VMMC_2_6V`, `STW_CONF1_VMMC_2_7V`, `STW_CONF1_VMMC_3_3V`, `STW_CONF1_MMC_LS_STATUS`, `STW_PCTL_REG_LO`, `STW_PCTL_REG_HI`, `STW_CONF1_V_MONITORING`, `STW_CONF1_IT_WARN`, and 8 more. Enums and enum-style groups: none declared in this header. Defined structs: `stw481x`.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
Direct includes are `linux/i2c.h`, `linux/regulator/machine.h`, `linux/regmap.h`, `linux/bitops.h`. It references kernel-facing types such as `i2c_client`, `regmap`.

## Integration Points
Integration points include the MFD parent probe, regmap configuration, regulator descriptors, IRQ masking/status handling, power-management hooks, and board/firmware data that names supplies and child devices.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions.
