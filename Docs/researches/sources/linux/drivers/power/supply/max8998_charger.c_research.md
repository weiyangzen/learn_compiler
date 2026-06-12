# Research: sources/linux/drivers/power/supply/max8998_charger.c

## Purpose

This platform driver exposes MAX8998/LP3974 charger status as a battery power_supply. It also programs end-of-charge, restart, and full-timeout charger configuration from parent platform data during probe.

## Important APIs and Data Structures

`struct max8998_battery_data` stores the child device, parent `max8998_dev`, and battery power_supply. `max8998_battery_get_property()` reads `MAX8998_REG_STATUS2` to report battery presence, charger online state, and charging status.

Probe uses `max8998_update_reg()` to configure `MAX8998_REG_CHGR1` and `MAX8998_REG_CHGR2` based on platform data fields `eoc`, `restart`, and `timeout`.

## Control Flow

Probe retrieves the parent MFD state and platform data, validates that platform data exists, allocates driver state, applies EOC/restart/timeout settings when specified, and registers the `max8998_pmic` battery power_supply. There is no IRQ handler or remove logic; properties are read directly from the PMIC when requested.

Status mapping uses bit 5 for charger online, bit 6 for full, bit 3 for charging, and bit 4 inverted for battery presence.

## Dependencies

The driver depends on MAX8998 MFD helper APIs and platform data, platform bus matching, and the power_supply class. It does not use regmap, extcon, or regulator APIs in this file.

## Integration Points

It binds to platform ID `max8998-battery` and expects to be created by the MAX8998 MFD. User-visible integration is the `max8998_pmic` battery power_supply.

## Risks

The driver depends on legacy platform data; missing data fails probe. It does not check return values from several configuration `max8998_update_reg()` calls, so failed writes may be ignored. There is no event notification path, so consumers must poll for changes. Charger control is documented as regulator-based but not implemented in this file.

## Test and Build Signals

Build requires MAX8998 MFD headers and power_supply support. Runtime validation should check valid and invalid platform-data values, register writes for EOC/restart/timeout encodings, power_supply registration, and status/presence/online behavior for representative `STATUS2` bit patterns.
