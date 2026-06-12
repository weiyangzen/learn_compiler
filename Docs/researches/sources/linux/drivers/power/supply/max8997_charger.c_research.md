# Research: sources/linux/drivers/power/supply/max8997_charger.c

## Purpose

This platform driver exposes MAX8997/MAX8966 charger and battery status through a battery power_supply. Charger control is delegated to a regulator named `charger`, and extcon events from the MUIC can enable/disable that regulator with different current limits.

## Important APIs and Data Structures

`struct charger_data` holds the child device, parent `max8997_dev`, battery power_supply, optional charger regulator, extcon device, notifier, and work item. `max8997_battery_get_property()` reads parent PMIC status bits to report status, presence, and online state.

`max8997_battery_extcon_evt_worker()` maps extcon charger types to current limits and enables or disables the regulator. Probe also programs end-of-charge current and timeout fields from parent platform data.

## Control Flow

Probe validates parent platform data, programs `MBCCTRL5` top-off current and `MBCCTRL1` timeout, allocates state, registers the battery power_supply, temporarily points the child OF node at the parent to request the optional `charger` regulator, restores the node, obtains extcon device `max8997-muic`, and, when regulator/extcon are available, registers work and an extcon notifier.

Property reads use `MAX8997_REG_STATUS4`: full status from bit 0, online from `DCINOK`, and battery presence from inverted `DETBAT`.

## Dependencies

The driver depends on the MAX8997 MFD core/private headers, regulator framework, extcon, devm work helpers, platform data, and power_supply. It uses parent I2C register helper functions rather than regmap.

## Integration Points

It binds to platform ID `max8997-battery`. Extcon integration is hard-coded to `max8997-muic`. The charger regulator is optional, but when present it is controlled according to USB charger type: SDP uses 450 mA, DCP/FAST/SLOW/CDP use 650 mA.

## Risks

The driver requires platform data even in DT-oriented systems, so missing `iodev->pdata` fails probe. Regulator lookup manipulates `pdev->dev.of_node` temporarily, which is fragile if future code assumes a stable node during probe. Failure to get the optional regulator is logged but failure to get the extcon returns probe failure even if regulator control is unavailable. Extcon current limits are fixed and not board-configurable.

## Test and Build Signals

Build requires MAX8997 MFD, extcon, regulator, and power_supply support. Runtime checks should verify platform-data validation, EOC/timeout register programming, status/presence/online bit mapping, optional regulator behavior, extcon notifier registration, and regulator enable/disable on charger connect/disconnect.
