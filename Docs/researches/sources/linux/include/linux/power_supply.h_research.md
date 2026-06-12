# Research: sources/linux/include/linux/power_supply.h

## Purpose
Defines the kernel power-supply class API, property namespace, battery information tables, registration interfaces, notifier hooks, and helper conversions for batteries, chargers, USB supplies, and fuel gauges.

## Important APIs/data structures
Enums define status, charge type, health, technology, capacity level, scope, property IDs, power-supply type, USB type, charge behavior, and notifier events. `union power_supply_propval` carries integer or string values. `struct power_supply_config`, `struct power_supply_desc`, `struct power_supply_ext`, and `struct power_supply` describe registration metadata, callbacks, extensions, and runtime class device state. Battery support includes OCV/resistance/maintenance tables and `struct power_supply_battery_info`. APIs cover get/put by name/reference, registration/devm registration, unregister, property get/set, supplier queries, notifier registration, battery info parsing, OCV/capacity/resistance conversion, extension registration, drvdata, iteration, and sysfs parsing helpers.

## Control flow
Drivers define a descriptor with property arrays and get/set callbacks, register a power supply, notify changes with `power_supply_changed()`, and optionally parse firmware battery info. Consumers find supplies by name or fwnode reference and query properties.

## Dependencies
Depends on device model, workqueues, notifier chains, thermal and LED triggers conditionally, fwnode/OF-style firmware data, and `CONFIG_POWER_SUPPLY`/`CONFIG_SYSFS` guards.

## Integration points
Central interface for charger drivers, fuel gauges, battery managers, USB power roles, thermal cooling, LED triggers, firmware battery descriptions, and user-space sysfs power data.

## Risks
Property units vary by enum and are easy to confuse; helper classifiers distinguish amps/watts. Callback availability must match `property_is_writeable`. Supplier names/references are string/firmware coupled. Disabled configs return stubs such as NULL or `-ENOSYS`.

## Test/build signals
Build with power-supply, thermal, LED, and sysfs combinations. Runtime tests should cover registration, property reads/writes, change notifications, battery-info parsing, supplier traversal, and extension registration.
