# Research: sources/linux/include/linux/mfd/samsung/rtc.h

## Purpose
This header defines Samsung S5M/S2M RTC register offsets and bit fields for time, alarm, update, and 12/24-hour control.

## Important APIs and Data Structures
The dominant symbol family is `S2MPG10_RTC` across 170 lines. Representative macros/constants: `RTC_I2C_ADDR`, `HOUR_12`, `HOUR_AMPM`, `HOUR_PM`, `S5M_ALARM0_STATUS`, `S5M_ALARM1_STATUS`, `S5M_UPDATE_AD`, `S2MPS_ALARM0_STATUS`, `S2MPS_ALARM1_STATUS`, `BCD_EN_SHIFT`, `BCD_EN_MASK`, `MODEL24_SHIFT`, `MODEL24_MASK`, `S5M_RTC_UDR_SHIFT`, `S5M_RTC_UDR_MASK`, `S2MPS_RTC_WUDR_SHIFT`, and 31 more. Enums and enum-style groups: `s5m_rtc_reg`, `s2mps_rtc_reg`, `s2mpg10_rtc_reg`. Representative enum values: `S5M_RTC_SEC`, `S5M_RTC_MIN`, `S5M_RTC_HOUR`, `S5M_RTC_WEEKDAY`, `S5M_RTC_DATE`, `S5M_RTC_MONTH`, `S5M_RTC_YEAR1`, `S5M_RTC_YEAR2`, `S5M_ALARM0_SEC`, `S5M_ALARM0_MIN`, `S5M_ALARM0_HOUR`, `S5M_ALARM0_WEEKDAY`, and 73 more.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types.

## Integration Points
Integration points are PMIC RTC drivers, alarm IRQ setup, BCD/time conversion, 12/24-hour mode handling, and wake-capable alarm status paths.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions.
