# Research: sources/linux/drivers/power/supply/max77976_charger.c

## Purpose

This I2C driver supports the Maxim MAX77976 battery charger. It detects the chip ID/revision, configures charger-buck mode, and exposes charger status, health, current limits, model, and manufacturer as a USB power_supply.

## Important APIs and Data Structures

`struct max77976` stores the I2C client, regmap, and allocated regmap fields. `max77976_reg_field[]` defines fields for chip revision, CHGIN OK, battery details, charge details, mode, charge current, charger protection, and input current. `max77976_psy_props` lists the exposed power_supply properties.

Main callbacks are `max77976_get_property()`, `max77976_set_property()`, and `max77976_property_is_writeable()`. Helpers map `CHG_DTLS` to status and charge type, `BAT_DTLS` to battery health, and raw current fields to microamp values using fixed min/max/step definitions.

## Control Flow

Probe allocates state, initializes an 8-bit I2C regmap, allocates all regmap fields, calls `max77976_detect()` to verify chip ID `0x76` and log version/revision, calls `max77976_configure()` to unlock charger-protected registers and set mode `MAX77976_MODE_CHARGER_BUCK`, then registers the USB power_supply.

Property reads are direct field reads. Writable properties for constant charge current and input current limit clamp values into the supported hardware range before writing selectors.

## Dependencies

The driver depends on I2C, regmap, regmap fields, and the power_supply class. Matching is through I2C ID `max77976-charger` and OF compatible `maxim,max77976`.

## Integration Points

The power_supply name is `max77976-charger`. It exposes writable standard power_supply properties rather than custom sysfs. There is no IRQ handling; consumers observe current register state on demand.

## Risks

The generic integer helper multiplies raw selectors by step and clamps, but does not add the documented minimum, so reported current limits may be offset from the hardware range. Setters clamp invalid inputs rather than rejecting out-of-range values, which can hide configuration mistakes. The driver enables charger-buck mode at probe and does not implement boost mode or suspend/remove shutdown logic.

## Test and Build Signals

Build requires regmap-field support. Runtime validation should check chip ID rejection, version/revision logging, charger-protection unlock, mode programming, power_supply registration, property mappings for all `CHG_DTLS` and `BAT_DTLS` states, and read/write behavior for current limit properties.
