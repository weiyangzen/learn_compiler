# Research: sources/linux/drivers/power/supply/ip5xxx_power.c

## Purpose
This file implements an I2C driver for Injoinic IP5xxx power-bank ICs. It exposes two power supplies: a battery endpoint for charger and battery telemetry/control, and a USB boost endpoint for output boost control.

## Important APIs and Data Structures
`struct ip5xxx` owns the regmap, an `initialized` flag, nested `regmap_field` pointers for charger, boost, battery ADC, button, and WLED registers, plus per-chip scaling constants.

`struct ip5xxx_regfield_config` describes register-bit layouts for chip variants. `ip51xx_fields` supports IP5108/IP5109/IP5207/IP5209-style devices; `ip5306_fields` marks unsupported fields with `REG_FIELD_UNSUPPORTED`.

The battery power supply exposes status, charge type, health, battery voltage, OCV, current, constant charge current, and constant charge voltage properties. Several properties are writable, including charger enable through `STATUS`, max design voltage, constant current, and constant voltage. The boost supply exposes writable `ONLINE` and `VOLTAGE_MIN_DESIGN`.

## Control Flow
`ip5xxx_power_probe()` allocates state, initializes an 8-bit regmap, selects the variant field layout from the OF match data, allocates regmap fields, then registers `"ip5xxx-battery"` and `"ip5xxx-boost"`.

Every property handler first calls `ip5xxx_initialize()`. Initialization replays essential runtime configuration after power-on or shutdown reset: disable light-load shutdown when supported, enable load power-up, enable long-press shutdown, enable power-on after VIN removal, enable NTC when supported, and configure button modes. `ip5xxx_read()` and `ip5xxx_write()` clear the initialized flag on bus errors because the chip may have gone to sleep or reset.

Battery getters translate charger status fields to power-supply status and charge type, convert ADC raw values to microvolts/microamps, and compute current/voltage settings from selector fields. Setters write selector fields directly after range/enum validation.

## Dependencies
The driver depends on I2C, regmap, regmap fields, OF match data, and power-supply core APIs.

## Integration Points
Device-tree compatibles include `"injoinic,ip5108"`, `"injoinic,ip5109"`, `"injoinic,ip5207"`, `"injoinic,ip5209"`, and `"injoinic,ip5306"`. Source-local registration uses `module_i2c_driver(ip5xxx_power_driver)`. User space interacts through two power-supply class devices.

## Risks
Unsupported fields return `-EOPNOTSUPP`, so some advertised properties may fail on variants that lack ADC/status registers, especially IP5306. The chip only responds while awake; reads and writes can fail after shutdown and initialization is retried lazily. Writable charger/boost settings use simple integer division and limited range checks, so invalid non-step values can silently map down to a register value.

## Test and Build Signals
Build signals visible in this source are `module_i2c_driver()`, the OF device table, and module metadata. Runtime test signals include registering both supplies, successful lazy initialization after power events, correct behavior after simulated I2C errors, and variant-specific property reads returning either valid values or expected unsupported errors. No self-test is included.
