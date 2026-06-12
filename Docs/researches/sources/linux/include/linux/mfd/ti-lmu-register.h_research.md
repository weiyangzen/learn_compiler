# Research: sources/linux/include/linux/mfd/ti-lmu-register.h

## Purpose
This header centralizes Texas Instruments LMU backlight, flash, regulator, fault, monitor, and boost register constants across LM363x/LM369x devices.

## Important APIs and Data Structures
The dominant symbol family is `LM3633_REG` across 212 lines. Representative macros/constants: `LM3631_REG_DEVCTRL`, `LM3631_LCD_EN_MASK`, `LM3631_BL_EN_MASK`, `LM3631_REG_BRT_LSB`, `LM3631_REG_BRT_MSB`, `LM3631_REG_BL_CFG`, `LM3631_BL_CHANNEL_MASK`, `LM3631_BL_DUAL_CHANNEL`, `LM3631_BL_SINGLE_CHANNEL`, `LM3631_MAP_MASK`, `LM3631_EXPONENTIAL_MAP`, `LM3631_REG_BRT_MODE`, `LM3631_MODE_MASK`, `LM3631_DEFAULT_MODE`, `LM3631_REG_SLOPE`, `LM3631_SLOPE_MASK`, and 126 more. Enums and enum-style groups: none declared in this header.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
Direct includes are `linux/bitops.h`.

## Integration Points
Integration points include LED/backlight, regulator, flash, fault-monitor, GPIO, notifier, and regmap users that share a TI LMU parent.

## Risks
The header exposes a large hardware contract; off-by-one enum use, wrong variant tables, or stale register offsets can silently target the wrong hardware field. Voltage selector masks and ramp-delay constants are safety-sensitive because incorrect values can over/under-voltage rails or break suspend sequencing.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; regulator descriptors produce correct voltage counts, enable masks, and suspend/ramp behavior.
