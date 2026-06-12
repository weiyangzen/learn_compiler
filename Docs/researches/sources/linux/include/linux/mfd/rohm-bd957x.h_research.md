# Research: sources/linux/include/linux/mfd/rohm-bd957x.h

## Purpose
This header captures the ROHM BD957x PMIC interrupt, watchdog, power trigger, and regulator-control register contract.

## Important APIs and Data Structures
The dominant symbol family is `BD957X_REG` across 140 lines. Representative macros/constants: `IRQS_SILENT_MS`, `BD957X_REG_SMRB_ASSERT`, `BD957X_REG_PMIC_INTERNAL_STAT`, `BD957X_REG_INT_THERM_STAT`, `BD957X_REG_INT_THERM_MASK`, `BD957X_REG_INT_OVP_STAT`, `BD957X_REG_INT_SCP_STAT`, `BD957X_REG_INT_OCP_STAT`, `BD957X_REG_INT_OVD_STAT`, `BD957X_REG_INT_UVD_STAT`, `BD957X_REG_INT_UVP_STAT`, `BD957X_REG_INT_SYS_STAT`, `BD957X_REG_INT_SYS_MASK`, `BD957X_REG_INT_MAIN_STAT`, `BD957X_REG_INT_MAIN_MASK`, `UVD_IRQ_VALID_MASK`, and 46 more. Enums and enum-style groups: `anonymous enum`. Representative enum values: `BD957X_VD50`, `BD957X_VD18`, `BD957X_VDDDR`, `BD957X_VD10`, `BD957X_VOUTL1`, `BD957X_VOUTS1`, `BD9576_INT_THERM`, `BD9576_INT_OVP`, `BD9576_INT_SCP`, `BD9576_INT_OCP`, `BD9576_INT_OVD`, `BD9576_INT_UVD`, and 2 more.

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
