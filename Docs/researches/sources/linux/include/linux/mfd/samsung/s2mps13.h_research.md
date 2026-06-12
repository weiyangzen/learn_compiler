# Research: sources/linux/include/linux/mfd/samsung/s2mps13.h

## Purpose
This header defines the S2MPS13 PMIC register map, regulator IDs, enable masks, voltage selector fields, and ramp/control constants used by Samsung MFD subdrivers.

## Important APIs and Data Structures
The dominant symbol family is `S2MPS13_REG` across 177 lines. Representative macros/constants: `S2MPS13_BUCK_RAMP_DELAY`, `S2MPS13_REG_WRSTBI_MASK`. Enums and enum-style groups: `s2mps13_reg`, `s2mps13_regulators`. Representative enum values: `S2MPS13_REG_ID`, `S2MPS13_REG_INT1`, `S2MPS13_REG_INT2`, `S2MPS13_REG_INT3`, `S2MPS13_REG_INT1M`, `S2MPS13_REG_INT2M`, `S2MPS13_REG_INT3M`, `S2MPS13_REG_ST1`, `S2MPS13_REG_ST2`, `S2MPS13_REG_PWRONSRC`, `S2MPS13_REG_OFFSRC`, `S2MPS13_REG_BU_CHG`, and 138 more.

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
