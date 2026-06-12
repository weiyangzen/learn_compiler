# Research: sources/linux/include/linux/mfd/samsung/s2mpg11.h

## Purpose
This header defines the S2MPG11 PMIC register map, regulator IDs, enable masks, voltage selector fields, and ramp/control constants used by Samsung MFD subdrivers.

## Important APIs and Data Structures
The dominant symbol family is `S2MPG11_PMIC` across 434 lines. Representative macros/constants: `S2MPG11_COMMON_INT_SRC`, `S2MPG11_COMMON_INT_SRC_PMIC`, `S2MPG11_PCTRLSEL_PWREN`, `S2MPG11_PCTRLSEL_PWREN_TRG`, `S2MPG11_PCTRLSEL_PWREN_MIF`, `S2MPG11_PCTRLSEL_PWREN_MIF_TRG`, `S2MPG11_PCTRLSEL_AP_ACTIVE_N`, `S2MPG11_PCTRLSEL_AP_ACTIVE_N_TRG`, `S2MPG11_PCTRLSEL_G3D_EN`, `S2MPG11_PCTRLSEL_G3D_EN2`, `S2MPG11_PCTRLSEL_AOC_VDD`, `S2MPG11_PCTRLSEL_AOC_RET`, `S2MPG11_PCTRLSEL_UFS_EN`, `S2MPG11_PCTRLSEL_LDO13S_EN`. Enums and enum-style groups: `s2mpg11_common_reg`, `s2mpg11_pmic_reg`, `s2mpg11_meter_reg`, `s2mpg11_regulators`. Representative enum values: `S2MPG11_COMMON_CHIPID`, `S2MPG11_COMMON_INT`, `S2MPG11_COMMON_INT_MASK`, `S2MPG11_COMMON_SPD_CTRL1`, `S2MPG11_COMMON_SPD_CTRL2`, `S2MPG11_COMMON_SPD_CTRL3`, `S2MPG11_COMMON_MON1SEL`, `S2MPG11_COMMON_MON2SEL`, `S2MPG11_COMMON_MONR`, `S2MPG11_COMMON_DEBUG_CTRL1`, `S2MPG11_COMMON_DEBUG_CTRL2`, `S2MPG11_COMMON_DEBUG_CTRL3`, and 374 more.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. It is intended to be paired with the Samsung common core/IRQ/RTC headers when building the full PMIC driver stack.

## Integration Points
Integration points include the MFD parent probe, regmap configuration, regulator descriptors, IRQ masking/status handling, power-management hooks, and board/firmware data that names supplies and child devices.

## Risks
The header exposes a large hardware contract; off-by-one enum use, wrong variant tables, or stale register offsets can silently target the wrong hardware field. Interrupt status and mask bits must be kept aligned; acknowledging or masking the wrong bit can lose wake, fault, alarm, or power-button events. Voltage selector masks and ramp-delay constants are safety-sensitive because incorrect values can over/under-voltage rails or break suspend sequencing.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; IRQ-domain or regmap-IRQ tables deliver the expected named events; regulator descriptors produce correct voltage counts, enable masks, and suspend/ramp behavior.
