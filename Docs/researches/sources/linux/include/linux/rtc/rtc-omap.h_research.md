# Research: sources/linux/include/linux/rtc/rtc-omap.h

## Purpose
This header declares the OMAP RTC power-off programming helper.

## Important APIs/Data Structures
The only API is `omap_rtc_power_off_program(struct device *dev)`.

## Control Flow
OMAP RTC or platform power-management code calls the helper to program RTC-backed power-off behavior for the supplied device.

## Dependencies
The function signature uses `struct device`; callers must have the device type visible through other includes.

## Integration Points
OMAP platform RTC drivers and system power-off paths use this hook to coordinate RTC hardware with shutdown/poweroff behavior.

## Risks
The header provides no stub, so consumers require a linked implementation when they reference it. Incorrect device ownership or calling context can fail poweroff programming.

## Test/Build Signals
Build OMAP RTC/power-management configurations. Runtime signals include successful poweroff programming and correct behavior across shutdown and wake-capable RTC scenarios.
