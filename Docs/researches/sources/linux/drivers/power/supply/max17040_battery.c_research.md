# Research: sources/linux/drivers/power/supply/max17040_battery.c

## Purpose
This file implements an I2C fuel-gauge driver for the MAX17040 family, including MAX17040/41/43/44/48/49/58/59 and the MAX77836 battery-compatible variant. It reports voltage, capacity, alert threshold, supplier-derived status, and optional temperature.

## Important APIs and Data Structures
`struct chip_data` captures per-chip reset value, VCELL conversion parameters, low-SOC alert support, RCOMP width, and SOC-change alert support. `struct max17040_chip` stores the I2C client, regmap, delayed work, registered battery, chip data, optional temperature IIO channel, cached SOC, alert threshold, double-SOC quirk, and RCOMP value.

The power-supply descriptor exposes `ONLINE`, `PRESENT`, `VOLTAGE_NOW`, `CAPACITY`, `CAPACITY_ALERT_MIN`, `STATUS`, and `TEMP`. Only `CAPACITY_ALERT_MIN` is writable.

## Control Flow
`max17040_probe()` checks SMBus byte support, allocates state, initializes a 16-bit big-endian regmap with 2-byte register stride, chooses chip data from I2C ID or OF match, parses OF data such as `maxim,double-soc`, `maxim,alert-low-soc-level`, and `maxim,rcomp`, optionally gets a `"temp"` IIO channel, registers the battery, reads chip version, resets older MAX17040/41 devices, programs RCOMP, then configures either IRQ alerts or polling work.

Polling work caches SOC and emits `power_supply_changed()` on changes. IRQ handling distinguishes SOC-change alerts from low-SOC alerts where supported, refreshes SOC, notifies userspace, and reprograms the low-SOC threshold.

Suspend disables SOC alert or cancels polling, and resume restores alert/polling behavior while handling wake IRQ state.

## Dependencies
The driver depends on I2C, regmap, optional OF properties, optional IIO temperature channel, delayed work, threaded IRQs, PM sleep hooks, and power-supply supplier lookups.

## Integration Points
OF compatibles and I2C IDs cover all supported MAX17040-family parts and `"maxim,max77836-battery"`. Source-local registration uses `module_i2c_driver(max17040_i2c_driver)`. `POWER_SUPPLY_PROP_STATUS` is delegated to a supplier with `power_supply_get_property_from_supplier()`.

## Risks
Alert-threshold range depends on the double-SOC quirk and is rejected if out of bounds. Several regmap reads ignore return values in low-level getters, which can propagate stale or zero-derived measurements. Devices with SOC alert use IRQs instead of polling; failed IRQ request logs a warning but leaves behavior dependent on setup path. Optional temperature returns `-ENODATA` when no IIO channel exists.

## Test and Build Signals
Build signals visible in this source are `module_i2c_driver()`, I2C/OF device tables, optional PM ops, and module metadata. Runtime signals include version reads, RCOMP programming, correct voltage/SOC conversion per chip, polling or IRQ uevents on SOC changes, writable capacity alert minimum, and suspend/resume alert behavior. No local self-test is present.
