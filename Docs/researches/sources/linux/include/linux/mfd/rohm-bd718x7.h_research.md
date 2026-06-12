# Research: sources/linux/include/linux/mfd/rohm-bd718x7.h

## Purpose
This header defines the shared register, interrupt, regulator, and power-state constants for ROHM BD71837/BD71847 PMIC MFD support.

## Important APIs and Data Structures
The dominant symbol family is `BD718XX_REG` across 313 lines. Representative macros/constants: `BD718XX_DVS_BUCK_VOLTAGE_NUM`, `BD718XX_4TH_NODVS_BUCK_VOLTAGE_NUM`, `BD718XX_LDO1_VOLTAGE_NUM`, `BD718XX_LDO2_VOLTAGE_NUM`, `BD718XX_LDO3_VOLTAGE_NUM`, `BD718XX_LDO4_VOLTAGE_NUM`, `BD718XX_LDO6_VOLTAGE_NUM`, `BD71837_BUCK5_VOLTAGE_NUM`, `BD71837_BUCK6_VOLTAGE_NUM`, `BD71837_BUCK7_VOLTAGE_NUM`, `BD71837_LDO5_VOLTAGE_NUM`, `BD71837_LDO7_VOLTAGE_NUM`, `BD71847_BUCK3_VOLTAGE_NUM`, `BD71847_BUCK4_VOLTAGE_NUM`, `BD71847_LDO5_VOLTAGE_NUM`, `REGLOCK_PWRSEQ`, and 93 more. Enums and enum-style groups: `anonymous enum`. Representative enum values: `BD718XX_BUCK1`, `BD718XX_BUCK2`, `BD718XX_BUCK3`, `BD718XX_BUCK4`, `BD718XX_BUCK5`, `BD718XX_BUCK6`, `BD718XX_BUCK7`, `BD718XX_BUCK8`, `BD718XX_LDO1`, `BD718XX_LDO2`, `BD718XX_LDO3`, `BD718XX_LDO4`, and 105 more.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
Direct includes are `linux/mfd/rohm-generic.h`, `linux/regmap.h`. It integrates with ROHM common MFD/regulator helpers where chip IDs, regmap state, and DVS levels are shared.

## Integration Points
Integration points include the MFD parent probe, regmap configuration, regulator descriptors, IRQ masking/status handling, power-management hooks, and board/firmware data that names supplies and child devices.

## Risks
The header exposes a large hardware contract; off-by-one enum use, wrong variant tables, or stale register offsets can silently target the wrong hardware field. Interrupt status and mask bits must be kept aligned; acknowledging or masking the wrong bit can lose wake, fault, alarm, or power-button events. Voltage selector masks and ramp-delay constants are safety-sensitive because incorrect values can over/under-voltage rails or break suspend sequencing.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; IRQ-domain or regmap-IRQ tables deliver the expected named events; regulator descriptors produce correct voltage counts, enable masks, and suspend/ramp behavior.
