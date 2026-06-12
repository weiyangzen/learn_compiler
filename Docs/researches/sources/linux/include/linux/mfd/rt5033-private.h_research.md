# Research: sources/linux/include/linux/mfd/rt5033-private.h

## Purpose
This private RT5033 header exposes the PMIC, charger, flash, regulator, fuel-gauge, and interrupt register definitions used internally by RT5033 MFD children.

## Important APIs and Data Structures
The dominant symbol family is `RT5033_REG` across 276 lines. Representative macros/constants: `RT5033_CHG_STAT_TYPE_MASK`, `RT5033_CHG_STAT_TYPE_PRE`, `RT5033_CHG_STAT_TYPE_FAST`, `RT5033_CHG_STAT_MASK`, `RT5033_CHG_STAT_DISCHARGING`, `RT5033_CHG_STAT_FULL`, `RT5033_CHG_STAT_CHARGING`, `RT5033_CHG_STAT_NOT_CHARGING`, `RT5033_CHGCTRL1_IAICR_MASK`, `RT5033_CHGCTRL1_TE_EN_MASK`, `RT5033_CHGCTRL1_HZ_MASK`, `RT5033_CHGCTRL1_MODE_MASK`, `RT5033_CHGCTRL2_CV_MASK`, `RT5033_CHGCTRL2_CV_SHIFT`, `RT5033_VENDOR_ID_MASK`, `RT5033_CHIP_REV_MASK`, and 94 more. Enums and enum-style groups: `rt5033_reg`, `rt5033_fuel_reg`. Representative enum values: `RT5033_REG_CHG_STAT`, `RT5033_REG_CHG_CTRL1`, `RT5033_REG_CHG_CTRL2`, `RT5033_REG_DEVICE_ID`, `RT5033_REG_CHG_CTRL3`, `RT5033_REG_CHG_CTRL4`, `RT5033_REG_CHG_CTRL5`, `RT5033_REG_RT_CTRL0`, `RT5033_REG_CHG_RESET`, `RT5033_REG_RT_CTRL1`, `RT5033_REG_FLED_FUNCTION1`, `RT5033_REG_FLED_FUNCTION2`, and 49 more.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types.

## Integration Points
Integration points include the MFD parent probe, regmap configuration, regulator descriptors, IRQ masking/status handling, power-management hooks, and board/firmware data that names supplies and child devices.

## Risks
The header exposes a large hardware contract; off-by-one enum use, wrong variant tables, or stale register offsets can silently target the wrong hardware field. Interrupt status and mask bits must be kept aligned; acknowledging or masking the wrong bit can lose wake, fault, alarm, or power-button events. Voltage selector masks and ramp-delay constants are safety-sensitive because incorrect values can over/under-voltage rails or break suspend sequencing.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; IRQ-domain or regmap-IRQ tables deliver the expected named events; regulator descriptors produce correct voltage counts, enable masks, and suspend/ramp behavior.
