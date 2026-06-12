# Research: sources/linux/drivers/power/supply/twl4030_madc_battery.c

## Purpose
This simple battery driver uses TWL4030 MADC IIO channels and platform calibration curves to expose a Li-ion battery through the power-supply class.

## Important APIs and Data Structures
- `struct twl4030_madc_battery` stores the registered battery supply, platform data, and IIO channels for temperature, charge current, and battery voltage.
- `struct twl4030_madc_bat_platform_data` supplies charging/discharging calibration arrays and nominal capacity.
- `twl4030_madc_bat_props` includes status, technology, voltage, current, capacity, charge, temperature, and time-to-empty properties.
- `twl4030_madc_bat_voltscale()` maps voltage to percentage by interpolating sorted calibration tables.

## Control Flow
Probe allocates state, obtains required IIO channels `temp`, `ichg`, and `vbat`, sorts charging and discharging calibration tables descending by voltage, stores platform data, and registers the battery power supply. Property reads fetch live IIO values, choose a charging or discharging calibration curve based on current, calculate capacity/charge/time estimates, and return fixed assumptions for presence and technology.

## Dependencies
The file depends on platform data from `linux/power/twl4030_madc_battery.h`, IIO consumer APIs, the kernel sort helper, and the power-supply core. It does not parse DT itself.

## Integration Points
It binds as platform driver `twl4030_madc_battery` and exposes supply name `twl4030_battery`. `external_power_changed` points directly at `power_supply_changed`, so upstream supply changes can trigger battery updates.

## Risks
Probe assumes non-NULL platform data and calibration arrays; invalid or missing platform data can crash or produce bogus capacity. IIO read errors can be treated as numeric values in some helper paths, notably charging status. Time-to-empty is a coarse estimate assuming 400 mA discharge. Battery presence is hardcoded true.

## Test and Build Signals
Build requires IIO and power-supply support plus the TWL4030 MADC battery platform header. Runtime tests should validate IIO channel acquisition, sorted calibration interpolation, capacity at voltage boundaries, behavior on IIO read failure, and `external_power_changed` notifications.
