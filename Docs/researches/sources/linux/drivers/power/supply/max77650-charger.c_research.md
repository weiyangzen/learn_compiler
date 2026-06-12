# Research: sources/linux/drivers/power/supply/max77650-charger.c

## Purpose

This platform driver exposes the MAX77650/MAX77651 charger block as a USB power_supply. It reports charger status, online state, and charge type, configures input voltage/current limits from device tree, and enables or disables charging based on charger-input status interrupts.

## Important APIs and Data Structures

`struct max77650_charger_data` contains the parent regmap and device pointer. `max77650_charger_properties` lists the exposed properties. The voltage and current limit tables define the only accepted DT values for `input-voltage-min-microvolt` and `input-current-limit-microamp`.

The core callbacks are `max77650_charger_get_property()`, `max77650_charger_enable()`, `max77650_charger_disable()`, and `max77650_charger_check_status()`. Register-field macros decode charger details and charger-input details from `MAX77650_REG_STAT_CHG_B`.

## Control Flow

Probe obtains the regmap from the MFD parent, looks up `CHG` and `CHGIN` IRQs, registers the same threaded handler for both, registers the `max77650` USB power_supply, optionally applies DT input voltage/current limits, and enables the charger. Remove disables the charger.

The IRQ handler reads charger status. Undervoltage or overvoltage lockout disables charging; a valid charger input enables charging; debounce/unknown states are ignored. Property reads map the same status register to `STATUS`, `ONLINE`, and `CHARGE_TYPE`.

## Dependencies

The driver depends on the MAX77650 MFD parent, platform IRQ resources named `CHG` and `CHGIN`, regmap, OF properties, and the power_supply class. It uses `dev_get_regmap(parent, NULL)`, so the parent must provide the register map.

## Integration Points

It is an MFD child platform device with compatible `maxim,max77650-charger` and platform alias `max77650-charger`. Its power_supply type is USB. The DT limit properties are standard charger properties but are accepted only when they match the driver's fixed tables exactly.

## Risks

The limit setters reject non-table values rather than rounding to the nearest supported setting. The `ONLINE` property reports the charging bit, not merely input validity, which may not match consumers expecting cable presence. IRQ-triggered enable/disable decisions are based on a single status read and do not notify power_supply consumers after every state decision.

## Test and Build Signals

Build requires the MFD header, regmap, platform bus, IRQ, OF, and power_supply support. Runtime validation should check both named IRQs resolve, invalid DT limits fail probe, valid limits program `CNFG_CHG_B`, lockout states disable charging, and sysfs properties match known `STAT_CHG_B` bit patterns.
