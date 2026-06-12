# Research: sources/linux/drivers/power/supply/stc3117_fuel_gauge.c

## Purpose
`stc3117_fuel_gauge.c` is an I2C fuel-gauge driver for the STMicroelectronics STC3117. It initializes gauge parameters, maintains persistent state in the chip RAM with CRC8, periodically samples battery data, and exposes voltage/current/OCV/capacity/temperature/presence as a battery power supply.

## Important APIs and Data Structures
- `union stc3117_internal_ram` represents the 16-byte internal RAM image, including test word, HRSOC, CC/VM configuration, SOC, state, and CRC.
- `struct stc3117_battery_info` stores voltage limits, capacity, and sense resistor derived from firmware/battery info.
- `struct stc3117_data` stores I2C client, regmap, delayed work, battery supply, RAM image, computed coefficients, live measurements, and presence.
- `stc3117_init()` validates chip ID, computes CC/VM coefficients, restores or initializes RAM, programs OCV/SOC/config registers, and saves CRC.
- `stc3117_task()` performs recurring health/state checks, data refresh, battery-fail handling, gauge restart, and RAM persistence.

## Control Flow
- `stc3117_probe()` allocates state, initializes 8-bit regmap, populates CRC8 table, registers the battery power supply, reads `shunt-resistor-micro-ohms`, gets battery info, initializes the gauge, sets up autocancel delayed work, and schedules an immediate update.
- `fuel_gauge_update_work()` calls `stc3117_task()` every two seconds.
- Property reads return cached values updated by the periodic task.
- Initialization preserves OCV when reprogramming parameters and attempts to restore SOC/HRSOC from valid RAM state.

## Dependencies
- I2C, regmap, power_supply battery-info helpers, CRC8, delayed work, and firmware properties.
- Compatible string is `st,stc3117`; I2C ID is `stc3117`.
- Requires `shunt-resistor-micro-ohms` and battery info with design capacity/voltage limits.

## Integration Points
- Registers a battery power supply named `stc3117-battery`.
- Uses generic battery-info firmware data for capacity and voltage scaling.
- Uses device-managed delayed work for periodic measurement updates.

## Risks
- Several regmap reads/writes in data sampling ignore return values or OR errors after earlier failures, which can preserve stale measurements.
- `power_supply_get_battery_info()` result is not released with `power_supply_put_battery_info()`.
- Properties are cached and may be up to two seconds old; no interrupt path exists.
- The OCV table is hardcoded unless `soc_tab` is prefilled, but this driver does not populate `soc_tab` from firmware.

## Test/Build Signals
- Build signal is `module_i2c_driver(stc3117_i2c_driver)`.
- Runtime tests should verify chip-ID failure, CRC/RAM restore and reinitialization paths, shunt-resistor scaling, periodic update scheduling/canceling, power_supply units, and battery removal/BATFAIL handling.
