# Research: sources/linux/include/linux/mfd/rohm-bd96801.h

## Purpose
This header defines the ROHM BD96801 PMIC top-level register map, lock protocol, interrupt sources, regulator IDs, and watchdog/fault status constants.

## Important APIs and Data Structures
The dominant symbol family is `BD96801_REG` across 217 lines. Representative macros/constants: `BD96801_REG_SSCG_CTRL`, `BD96801_REG_SHD_INTB`, `BD96801_LDO5_VOL_LVL_REG`, `BD96801_LDO6_VOL_LVL_REG`, `BD96801_LDO7_VOL_LVL_REG`, `BD96801_REG_BUCK_OVP`, `BD96801_REG_BUCK_OVD`, `BD96801_REG_LDO_OVP`, `BD96801_REG_LDO_OVD`, `BD96801_REG_BOOT_OVERTIME`, `BD96801_REG_WD_TMO`, `BD96801_REG_WD_CONF`, `BD96801_REG_WD_FEED`, `BD96801_REG_WD_FAILCOUNT`, `BD96801_REG_WD_ASK`, `BD96801_REG_WD_STATUS`, and 51 more. Enums and enum-style groups: `anonymous enum`. Representative enum values: `BD96801_OTP_ERR_STAT`, `BD96801_DBIST_ERR_STAT`, `BD96801_EEP_ERR_STAT`, `BD96801_ABIST_ERR_STAT`, `BD96801_PRSTB_ERR_STAT`, `BD96801_DRMOS1_ERR_STAT`, `BD96801_DRMOS2_ERR_STAT`, `BD96801_SLAVE_ERR_STAT`, `BD96801_VREF_ERR_STAT`, `BD96801_TSD_ERR_STAT`, `BD96801_UVLO_ERR_STAT`, `BD96801_OVLO_ERR_STAT`, and 72 more.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. It integrates with ROHM common MFD/regulator helpers where chip IDs, regmap state, and DVS levels are shared.

## Integration Points
Integration points include the MFD parent probe, regmap configuration, regulator descriptors, IRQ masking/status handling, power-management hooks, and board/firmware data that names supplies and child devices.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings. Interrupt status and mask bits must be kept aligned; acknowledging or masking the wrong bit can lose wake, fault, alarm, or power-button events. Voltage selector masks and ramp-delay constants are safety-sensitive because incorrect values can over/under-voltage rails or break suspend sequencing.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; IRQ-domain or regmap-IRQ tables deliver the expected named events; regulator descriptors produce correct voltage counts, enable masks, and suspend/ramp behavior.
