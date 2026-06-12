# Research: sources/linux/drivers/power/supply/ds2780_battery.c

## Purpose
Provides a platform power-supply wrapper for a Maxim/Dallas DS2780 1-Wire fuel gauge. It exposes live battery telemetry and writable calibration/sysfs controls backed by the DS2780 1-Wire slave helper.

## Important APIs/Data Structures
`struct ds2780_device_info` stores the platform device, registered battery, descriptor, and parent 1-Wire device. Helper functions read/write 8-bit, 16-bit, and block registers through `w1_ds2780_io()`. Sysfs attributes expose PMOD, sense resistor value, RSGAIN, PIO pin, and binary user/parameter EEPROM windows.

## Control Flow
Probe creates a power-supply descriptor named from the platform device, attaches the DS2780 sysfs attribute groups through `psy_cfg.attr_grp`, and registers the battery. Property reads synchronously query hardware for voltage, temperature, current, average current, status, capacity, accumulated charge, and remaining charge. Status is derived from current sign and capacity.

## Dependencies
Depends on the DS2780 1-Wire slave header/helper in `drivers/w1/slaves`, platform bus wrapping, power-supply core, and sysfs binary attributes.

## Integration Points
The driver expects its platform device parent to be the 1-Wire slave device. It registers platform driver `"ds2780-battery"` and module alias `platform:ds2780-battery`.

## Risks
Calibration attributes write EEPROM and can permanently alter gauge behavior. Current and charge conversions divide by the sense resistor value, and zero sense-resistor data returns errors. The status logic does not consult `power_supply_am_i_supplied()`, so charge/discharge inference is purely current/capacity based. There is no polling work, so userspace reads drive updates.

## Test/Build Signals
Build registration uses `module_platform_driver()`. Runtime validation should read all standard properties, verify sysfs calibration bounds, check EEPROM bin read/write behavior, and test error handling when sense resistor or 1-Wire reads fail.
