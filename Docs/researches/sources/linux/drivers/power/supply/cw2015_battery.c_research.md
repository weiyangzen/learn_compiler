# Research: sources/linux/drivers/power/supply/cw2015_battery.c

## Purpose
Implements a CellWise CW2013/CW2015 I2C fuel-gauge battery driver. It uploads an optional battery profile, polls SoC/voltage/time-to-empty, derives charge status from external supply state, and reports battery properties through the power-supply class.

## Important APIs/Data Structures
`struct cw_battery` stores device/regmap pointers, delayed work, battery info, optional 64-byte profile, cached SoC, voltage, status, time-to-empty, charge counter, polling interval, alert level, and error counters. The regmap configuration restricts readable, writeable, and volatile register ranges.

## Control Flow
`cw_bat_probe()` parses device properties, initializes the I2C regmap, calls `cw_init()` to wake/configure the gauge and upload/replace profile data if needed, registers `cw2015-battery`, obtains battery info, then starts an ordered delayed-work loop. `cw_bat_work()` checks sleep mode, attempts reset when needed, updates SoC, voltage, charger status, derived status, and time-to-empty, emits `power_supply_changed()` if cached data changed, and requeues itself. Suspend cancels the work; resume queues it immediately.

## Dependencies
Uses I2C, regmap, firmware/device properties, `power_supply_get_battery_info()`, `power_supply_am_i_supplied()`, and devm delayed-work helpers.

## Integration Points
Device-tree compatible is `cellwise,cw2015`; I2C id is `"cw2015"`. It consumes a monitored battery node for design capacity and external supplies for charging state.

## Risks
Invalid SoC or stuck charging SoC triggers gauge resets, but repeated communication failures can leave stale values. `cw_battery_get_property()` falls through with success for unknown default paths in the outer switch, so unsupported paths rely on the property list to avoid calls. Profile update touches persistent gauge state and depends on a correctly sized `cellwise,battery-profile`.

## Test/Build Signals
Build hooks are `module_i2c_driver()` and `MODULE_DEVICE_TABLE(of, ...)`. Runtime signals include profile upload logs, periodic `power_supply_changed()`, suspend/resume work behavior, battery-info fallback warning, and property values for capacity, voltage, current estimate, charge counters, and time-to-empty.
