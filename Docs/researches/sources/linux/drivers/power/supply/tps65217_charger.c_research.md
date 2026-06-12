# Research: sources/linux/drivers/power/supply/tps65217_charger.c

## Purpose
This driver manages the TI TPS65217 charger and exposes AC/USB power presence as a mains power-supply `ONLINE` property.

## Important APIs and Data Structures
- `struct tps65217_charger` stores the parent MFD handle, device, registered power supply, online state, previous state, and optional polling task.
- `CHARGER_STATUS_PRESENT` combines `TPS65217_STATUS_ACPWR` and `TPS65217_STATUS_USBPWR`.
- `tps65217_charger_desc` defines the `tps65217-charger` mains supply with `POWER_SUPPLY_PROP_ONLINE`.
- Register helpers from the TPS65217 MFD are used for status reads and charger configuration.

## Control Flow
Probe allocates state, registers the power supply, looks up named `USB` and `AC` IRQs, configures the charger NTC setting, then either starts a polling task if either IRQ is missing or requests threaded IRQs for both sources. The IRQ/poll callback reads `TPS65217_REG_STATUS`, enables charging when AC or USB power is present, clears `online` when absent, emits `power_supply_changed()` on transitions, and logs whether charging is active from `TPS65217_REG_CHGCONFIG0`. Remove stops the polling task when present.

## Dependencies
The driver depends on the TPS65217 MFD core, platform IRQ resources named `USB` and `AC`, kthread/freezer APIs for polling fallback, and the power-supply core.

## Integration Points
It binds to platform name `tps65217-charger` and OF compatible `ti,tps65217-charger`. It uses the parent MFD device data for register access and exposes its firmware node in `power_supply_config`.

## Risks
Missing either IRQ forces polling rather than using the available IRQ, which is simpler but less efficient. `tps65217_enable_charging()` treats `online` as "charger already enabled"; if hardware state changes without a matching software transition, enable writes may be skipped. Probe calls the IRQ handler inside the request loop, so initial state may be checked twice.

## Test and Build Signals
Build coverage requires TPS65217 MFD symbols and power-supply support. Runtime signals include successful registration, correct online transitions for AC and USB power, charging enable bit writes, polling fallback behavior, and clean kthread stop on driver removal.
