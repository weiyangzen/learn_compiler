# Research: sources/linux/drivers/power/supply/lenovo_yoga_c630_battery.c

## Purpose
This file implements battery and USB adapter power supplies for the Lenovo Yoga C630 embedded controller. It reads EC registers, caches battery status for a short interval, handles EC notifications, and exposes either charge-based or energy-based battery properties depending on the EC unit mode.

## Important APIs and Data Structures
`struct yoga_c630_psy` stores the EC handle, fwnode, notifier, mutex, adapter and battery supplies, cache timestamp, unit mode, adapter online state, and cached battery design/runtime fields.

Battery descriptors are split into mA/mAh-style and mWh-style property sets. Adapter properties include `ONLINE` and `USB_TYPE`, with type fixed to USB-C. EC register constants define all battery, adapter, capacity, voltage, current, and presence fields.

## Control Flow
`yoga_c630_psy_probe()` allocates state for an auxiliary device, registers the adapter power supply, reads static battery info under the mutex, registers the battery power supply with the descriptor matching `unit_mA`, and registers for EC notifications.

`yoga_c630_psy_update_bat_info()` reads battery presence, unit mode, design capacity/voltage, and full charge capacity, with 50 ms sleeps between reads to match firmware behavior. `yoga_c630_psy_maybe_update_bat_status()` refreshes status, remaining capacity, voltage, and current only when the 10-second cache expires. Adapter status is refreshed per adapter property read.

`yoga_c630_psy_notify()` handles EC events by refreshing battery information, re-registering the battery supply if units changed, and issuing `power_supply_changed()` for adapter and/or battery.

## Dependencies
The driver depends on the auxiliary bus, the Lenovo Yoga C630 EC platform-data API, notifier callbacks, mutex locking, jiffies cache timing, and the power-supply subsystem.

## Integration Points
The auxiliary ID is `YOGA_C630_MOD_NAME "." YOGA_C630_DEV_PSY`, and source-local registration uses `module_auxiliary_driver(yoga_c630_psy_driver)`. It uses the parent fwnode for both supplies and supplies the battery from the adapter config.

## Risks
Battery registration can be torn down and recreated if EC unit mode changes, so userspace may see a device replacement. Property reads return `-ENODEV` for most fields when the battery is absent. The code relies on undocumented EC timing and sleeps after reads. Error handling in notification refresh ignores the return value from the static-info update path.

## Test and Build Signals
Build signals visible in this source are `module_auxiliary_driver()`, `MODULE_DEVICE_TABLE(auxiliary, ...)`, and module metadata. Runtime signals include adapter online changes on EC events, cached battery values refreshing after `LENOVO_EC_CACHE_TIME`, and correct descriptor selection for charge versus energy units. No standalone tests are present.
