# Research: sources/linux/include/linux/power/twl4030_madc_battery.h

## Purpose
Defines calibration and platform data for Li-ion batteries measured through the TWL4030 MADC.

## Important APIs/data structures
`struct twl4030_madc_bat_calibration` maps a voltage in millivolts to a capacity level percentage, with voltage `-1` used as an end marker. `struct twl4030_madc_bat_platform_data` carries total capacity in uAh plus charging and discharging calibration arrays and their sizes.

## Control flow
Board code provides charging and discharging curves. The driver reads battery voltage through MADC, selects the appropriate curve, converts voltage to level, and reports battery state via power-supply.

## Dependencies
The header is self-contained for its structures, using plain integer types. It conceptually depends on the TWL4030 MADC battery driver and power-supply reporting path.

## Integration points
Used by TWL4030 MADC battery platform code, voltage-to-capacity conversion, and power-supply reporting.

## Risks
Calibration curves must be monotonic and match the cell chemistry. Charging and discharging curves differ, and a missing `-1` sentinel or wrong size can make table walking unsafe in implementation code.

## Test/build signals
Build the TWL4030 MADC battery driver. Runtime validation should compare reported capacity against measured voltage on both charging and discharging curves.
