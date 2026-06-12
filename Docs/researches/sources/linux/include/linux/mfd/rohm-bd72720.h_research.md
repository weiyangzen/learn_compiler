# Research: sources/linux/include/linux/mfd/rohm-bd72720.h

## Purpose
This header describes the ROHM BD72720 PMIC register map, interrupt masks, regulator identifiers, and watchdog/power sequencing constants used by its MFD children.

## Important APIs and Data Structures
The dominant symbol family is `BD72720_REG` across 634 lines. Representative macros/constants: `BD72720_INT_LONGPUSH_MASK`, `BD72720_INT_MIDPUSH_MASK`, `BD72720_INT_SHORTPUSH_MASK`, `BD72720_INT_PUSH_MASK`, `BD72720_INT_HALL_DET_MASK`, `BD72720_INT_HALL_TGL_MASK`, `BD72720_INT_WDOG_MASK`, `BD72720_INT_SWRESET_MASK`, `BD72720_INT_SEQ_DONE_MASK`, `BD72720_INT_PGFAULT_MASK`, `BD72720_INT_BUCK1_DVS_MASK`, `BD72720_INT_BUCK2_DVS_MASK`, `BD72720_INT_BUCK3_DVS_MASK`, `BD72720_INT_BUCK4_DVS_MASK`, `BD72720_INT_BUCK5_DVS_MASK`, `BD72720_INT_BUCK6_DVS_MASK`, and 87 more. Enums and enum-style groups: `anonymous enum`. Representative enum values: `BD72720_BUCK1`, `BD72720_BUCK2`, `BD72720_BUCK3`, `BD72720_BUCK4`, `BD72720_BUCK5`, `BD72720_BUCK6`, `BD72720_BUCK7`, `BD72720_BUCK8`, `BD72720_BUCK9`, `BD72720_BUCK10`, `BD72720_BUCK11`, `BD72720_LDO1`, and 420 more.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
Direct includes are `linux/regmap.h`. It integrates with ROHM common MFD/regulator helpers where chip IDs, regmap state, and DVS levels are shared.

## Integration Points
Integration points include the MFD parent probe, regmap configuration, regulator descriptors, IRQ masking/status handling, power-management hooks, and board/firmware data that names supplies and child devices.

## Risks
The header exposes a large hardware contract; off-by-one enum use, wrong variant tables, or stale register offsets can silently target the wrong hardware field. Interrupt status and mask bits must be kept aligned; acknowledging or masking the wrong bit can lose wake, fault, alarm, or power-button events. Voltage selector masks and ramp-delay constants are safety-sensitive because incorrect values can over/under-voltage rails or break suspend sequencing.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; IRQ-domain or regmap-IRQ tables deliver the expected named events; regulator descriptors produce correct voltage counts, enable masks, and suspend/ramp behavior.
