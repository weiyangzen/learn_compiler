# Research: sources/linux/drivers/power/supply/ds2781_battery.c

## Purpose
Provides a platform power-supply wrapper for a Maxim/Dallas DS2781 1-Wire fuel gauge. It is structurally close to the DS2780 driver but uses DS2781 register definitions and status logic that considers external supply state.

## Important APIs/Data Structures
`struct ds2781_device_info` contains the platform device, registered battery, descriptor, and parent 1-Wire device. Register helpers call `w1_ds2781_io()` and EEPROM helpers call DS2781 copy/recall commands. The driver exposes the same calibration sysfs shape as DS2780: PMOD, sense resistor, RSGAIN, PIO pin, and binary parameter/user EEPROM.

## Control Flow
Probe allocates state, builds a battery descriptor from the platform device name, attaches sysfs groups, and registers the battery. Property reads perform direct hardware transactions for voltage, temperature, current, average current, status, capacity, charge counter, and charge now. `ds2781_get_status()` checks whether the battery is externally supplied, then maps full capacity, current above 50 mA, and noncharging cases into Linux power-supply status.

## Dependencies
Depends on the DS2781 1-Wire slave helper header, platform bus, power-supply core, EEPROM copy/recall commands, and sysfs binary attributes.

## Integration Points
The platform device is expected to be created below a DS2781 1-Wire slave. Driver name and module alias are `"ds2781-battery"`.

## Risks
Persistent EEPROM writes are available to userspace through sysfs. Sense-resistor zero values make current and charge reads fail. The status path depends on `power_supply_am_i_supplied()`, so missing supplier relationships can force discharging even when hardware current suggests otherwise. As with DS2780, updates are synchronous on property reads, not event-driven.

## Test/Build Signals
Build uses `module_platform_driver()`. Runtime checks should cover standard power-supply properties, supplied/not-supplied status transitions, sysfs calibration range validation, EEPROM binary access, and error returns from 1-Wire transactions.
