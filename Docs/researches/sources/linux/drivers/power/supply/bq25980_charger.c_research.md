# Research: sources/linux/drivers/power/supply/bq25980_charger.c

## Purpose
This file implements the I2C power-supply driver for TI BQ25980-family switched-capacitor/direct chargers, including BQ25980, BQ25975, and BQ25960 variants. It registers a charger power supply for bus-side controls and telemetry plus a battery power supply for battery-side ADC and maximum charge limits.

## Important APIs/Data Structures
`struct bq25980_device` stores the I2C client, regmap, mutex, cached `struct bq25980_state`, selected `struct bq25980_chip_info`, firmware/init data, watchdog timeout, model name, and registered charger/battery supplies. `struct bq25980_chip_info` carries per-chip register defaults, regmap config, OVP/OCP min/max/step/offset data, and battery protection limits.

Key helpers include `bq25980_get_state()`, input current and voltage limit getters/setters, charge current and voltage setters, `bq25980_set_bypass()`, `bq25980_set_chg_en()`, ADC readers, `bq25980_parse_dt()`, `bq25980_hw_init()`, and `bq25980_probe()`. Integration with the kernel is through `bq25980_power_supply_desc`, `bq25980_battery_desc`, I2C/OF match tables, and `module_i2c_driver(bq25980_driver)`.

## Control Flow
Probe allocates device state, selects chip data from the I2C id, initializes an 8-bit regmap with the variant's defaults and volatile ranges, parses firmware properties for watchdog, switched-capacitor and bypass OVP/OCP limits, registers both power supplies, optionally requests a threaded IRQ, then initializes hardware.

Hardware initialization programs the watchdog field, reads battery information from the charger power-supply node, caches maximum charge current and voltage, optionally enables bypass mode, programs the initial input current and voltage limits for either bypass or switched-capacitor operation, and enables ADC conversions. Property getters refresh chip state under the mutex, report health/status/charge type from state bits, and read ADC or limit registers as needed. Property setters clamp requested values into the selected chip's limits and write both primary and alarm registers where required.

IRQ handling reads the current state, compares it against the cached state, updates the cache under the mutex, and notifies the charger power supply when a status, protection, watchdog, online, HiZ, or bypass bit changes.

## Dependencies
The driver depends on I2C, regmap with `REGCACHE_MAPLE`, power-supply core and battery-info parsing, threaded IRQs, firmware/device properties, and the local `bq25980_charger.h` register and limit definitions.

## Integration Points
The charger supply is named `bq25980-charger`, supplies `main-battery`, and provides writable input current, input voltage, charge current, charge voltage, charge type, and status controls. The companion `bq25980-battery` supply exposes battery-side current/voltage ADC readings and maximum charge current/voltage learned from `power_supply_get_battery_info()`. Device-tree compatible strings choose the chip variant and board policy values.

## Risks
The probe path uses I2C id data for chip selection even though OF match entries carry variant data, so correct device-id binding matters. Limit conversion depends on bypass state, and changing charge type changes the valid range for bus OVP/OCP programming. Several setters mirror values into alarm registers; partial write failures can leave operational and alarm thresholds diverged. `bq25980_set_hiz()` passes all-bits or zero as the field value to `regmap_update_bits()`, which relies on the mask to narrow the write. Battery info is required during hardware init; missing monitored-battery data fails probe.

## Test/Build Signals
Build signals are successful compilation of this file with `bq25980_charger.h`, I2C, regmap, and power-supply enabled. Runtime signals include variant-specific regmap defaults loading, DT limit validation rejecting out-of-range OVP/OCP values, registration of both charger and battery supplies, ADC properties returning microvolt/microamp values, writable sysfs controls clamping to chip limits, IRQ notifications on fault/status changes, and hardware init failing clearly when battery info is absent.
