# Research: sources/linux/include/linux/mfd/samsung/s2mpu02.h

## Purpose
This header defines the S2MPU02 PMIC register map, regulator IDs, enable masks, voltage selector fields, and ramp/control constants used by Samsung MFD subdrivers.

## Important APIs and Data Structures
The dominant symbol family is `S2MPU02_REG` across 189 lines. Representative macros/constants: `S2MPU02_BUCK1234_MIN_600MV`, `S2MPU02_BUCK5_MIN_1081_25MV`, `S2MPU02_BUCK6_MIN_1700MV`, `S2MPU02_BUCK7_MIN_900MV`, `S2MPU02_BUCK1234_STEP_6_25MV`, `S2MPU02_BUCK5_STEP_6_25MV`, `S2MPU02_BUCK6_STEP_2_50MV`, `S2MPU02_BUCK7_STEP_6_25MV`, `S2MPU02_BUCK1234_START_SEL`, `S2MPU02_BUCK5_START_SEL`, `S2MPU02_BUCK6_START_SEL`, `S2MPU02_BUCK7_START_SEL`, `S2MPU02_BUCK_RAMP_DELAY`, `S2MPU02_LDO_MIN_900MV`, `S2MPU02_LDO_MIN_1050MV`, `S2MPU02_LDO_MIN_1600MV`, and 19 more. Enums and enum-style groups: `S2MPU02_reg`, `S2MPU02_regulators`. Representative enum values: `S2MPU02_REG_ID`, `S2MPU02_REG_INT1`, `S2MPU02_REG_INT2`, `S2MPU02_REG_INT3`, `S2MPU02_REG_INT1M`, `S2MPU02_REG_INT2M`, `S2MPU02_REG_INT3M`, `S2MPU02_REG_ST1`, `S2MPU02_REG_ST2`, `S2MPU02_REG_PWRONSRC`, `S2MPU02_REG_OFFSRC`, `S2MPU02_REG_BU_CHG`, and 110 more.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. It is intended to be paired with the Samsung common core/IRQ/RTC headers when building the full PMIC driver stack.

## Integration Points
Integration points include the MFD parent probe, regmap configuration, regulator descriptors, IRQ masking/status handling, power-management hooks, and board/firmware data that names supplies and child devices.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings. Voltage selector masks and ramp-delay constants are safety-sensitive because incorrect values can over/under-voltage rails or break suspend sequencing.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; regulator descriptors produce correct voltage counts, enable masks, and suspend/ramp behavior.
