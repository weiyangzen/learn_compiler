# Research: sources/linux/drivers/power/supply/mp2629_charger.c

## Purpose

This platform driver supports the MP2629 charger block below an MFD parent. It registers separate USB and battery power supplies, exposes ADC-backed voltage/current readings, provides writable charger/input/current/voltage limits, reports faults, and enables charging at probe.

## Important APIs and Data Structures

`struct mp2629_charger` stores the device, cached status/fault, parent regmap, regmap fields, IRQ lock, USB and battery power supplies, and IIO ADC channels. `struct mp2629_prop` plus `props[]` defines min/max/step conversion for input current, input voltage, charge current, charge voltage, precharge current, and termination current.

USB callbacks are `mp2629_charger_usb_get_prop()`, `mp2629_charger_usb_set_prop()`, and `mp2629_charger_usb_prop_writeable()`. Battery callbacks are `mp2629_charger_battery_get_prop()`, `mp2629_charger_battery_set_prop()`, and `mp2629_charger_battery_prop_writeable()`. A custom sysfs attribute `batt_impedance_compensation` reads/writes the impedance compensation field.

## Control Flow

Probe retrieves parent MFD data and regmap, gets the parent IRQ, allocates all regmap fields, obtains all IIO ADC channels by name, registers a cleanup action that disables charging, registers the USB power_supply, registers the battery power_supply with the custom sysfs group, enables charging by writing charge-control bits, disables the watchdog, initializes the mutex, requests the threaded IRQ, and unmasks selected interrupt bits.

USB property reads report online/type from `MP2629_REG_STATUS` and voltage/current from IIO channels. Battery property reads combine IIO measurements, regmap-field limits, a capacity estimate from battery voltage divided by configured charge voltage limit, cached faults, and charge-status bits. IRQ handling reads the fault register first and caches/logs faults; if there is no fault, it reads status and sends `power_supply_changed()` for USB or battery changes.

## Dependencies

The driver depends on the MP2629 MFD parent, regmap fields, IIO consumer channels, platform IRQs, mutexes, and the power_supply class. It expects ADC channels named `mp2629-batt-volt`, `mp2629-system-volt`, `mp2629-input-volt`, `mp2629-batt-current`, and `mp2629-input-current`.

## Integration Points

The OF compatible is `mps,mp2629_charger`. The USB supply reports USB type values for SDP/CDP/DCP/PD_DRP/unknown. The battery supply exposes standard writable charge limit properties and the impedance compensation sysfs attribute.

## Risks

Some charge status comparisons use values such as `0x10` and `0x11` after shifting a two-bit field, so charging/full states may not be reached as intended. Fault state is cached but never cleared in this driver after a later no-fault interrupt, which can leave health stale. The capacity estimate is a simple voltage-to-charge-voltage ratio, not a fuel-gauge SOC. USB power_supply registration passes `NULL` config, while get_property fetches driver data from the parent device; this depends on platform driver data rather than power_supply drvdata.

## Test and Build Signals

Build requires MP2629 MFD, IIO consumer, regmap-field, IRQ, and power_supply support. Runtime validation should check ADC channel acquisition, both power_supply registrations, charge enable and watchdog disable writes, IRQ fault logging and change notifications, writable property bounds, impedance sysfs read/write scaling, and charge-status decoding against raw register states.
