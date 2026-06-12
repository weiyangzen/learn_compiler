# Research: sources/linux/drivers/power/supply/bq27xxx_battery.c

## Purpose
This file is the shared core for TI BQ27xxx battery fuel gauges. It abstracts chip-specific register layouts and bus operations, registers a battery power supply, reads capacity/voltage/current/temperature/time/health properties, manages polling and external-power updates, and optionally programs gauge data memory from monitored-battery firmware data.

## Important APIs/Data Structures
The core uses `struct bq27xxx_device_info` from the public BQ27xxx header. It expects bus callbacks for read, write, bulk read, and bulk write, then fills common fields such as register table, options, unseal key, data-memory table, cached register state, delayed work, and power-supply object.

Important local data includes `enum bq27xxx_reg_index`, per-chip register arrays, per-chip property arrays, `struct bq27xxx_dm_reg`, data-memory buffers, chip option bits such as `BQ27XXX_O_ZERO`, `BQ27XXX_O_CFGUP`, `BQ27XXX_O_RAM`, `BQ27XXX_O_SOC_SI`, and the `bq27xxx_chip_data` table. Exported APIs are `bq27xxx_battery_setup()`, `bq27xxx_battery_update()`, `bq27xxx_battery_teardown()`, and `bq27xxx_battery_battery_pm_ops`.

## Control Flow
Bus wrappers allocate a `struct bq27xxx_device_info`, set chip id, name, and bus callbacks, then call `bq27xxx_battery_setup()`. Setup initializes delayed work and the mutex, selects per-chip register/property/data-memory metadata, registers a battery power supply, applies monitored-battery data-memory settings when supported, performs an initial update, and adds the device to a global list used by the poll-interval module parameter.

The update path reads flags and state-of-charge, derives charging status from signed current when needed, compares against cached data, calls `power_supply_changed()` on meaningful changes, updates `last_update`, and requeues polling if enabled. Property reads refresh stale cache older than five seconds, reject most properties when cached flags indicate read failure, then read or compute the requested value. Data-memory programming unseals the gauge, reads 32-byte blocks with checksum validation, updates supported design capacity/energy/termination-voltage fields, writes dirty blocks with chip-specific cfgupdate handling, reseals the gauge, and optionally resets.

## Dependencies
The file depends on the power-supply core, delayed workqueues, module parameters, mutex/list infrastructure, firmware battery-info parsing, jiffies, endian helpers, and bus callbacks supplied by transport files such as the I2C and HDQ drivers. It also depends on the public `linux/power/bq27xxx_battery.h` contract for device info, chip ids, and bus operation signatures.

## Integration Points
This core is shared by `bq27xxx_battery_i2c.c` and `bq27xxx_battery_hdq.c`. It registers the actual battery power supply and exposes common PM operations to bus drivers. `external_power_changed` schedules a quick re-read after charger plug or unplug. Module parameters `poll_interval` and `dt_monitored_battery_updates_nvm` control global polling and whether DT battery data can update NVM-backed gauges.

## Risks
The file supports many chips with different register sizes, flags, units, data-memory capabilities, and special cases; an incorrect chip id maps to wrong units or invalid register addresses. Data-memory writes can alter NVM or flash, so unseal keys, checksum handling, cfgupdate timing, and the explicit warning not to reread checksum after writes are safety critical. Polling is global and dynamically rescheduled across all devices. Cached negative flags suppress most properties, making transport read errors visible as battery disappearance. Some design properties are noted as TODO even when data-memory writes configure them.

## Test/Build Signals
Build signals are exported symbols resolving for the bus drivers and successful compilation with each enabled chip table. Runtime signals include power-supply registration with the transport-provided name, initial update completing without negative flags, periodic polling controlled by `poll_interval`, IRQ or external-power updates producing `power_supply_changed()`, sane unit conversions for BQ27000-style and newer gauges, monitored-battery data validation logs, suspend canceling delayed work, and resume scheduling an immediate update.
