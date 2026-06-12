# Research: sources/linux/drivers/staging/greybus/power_supply.c

## Purpose
`power_supply.c` maps Greybus Power Supply protocol devices into Linux `power_supply` class devices. It discovers remote supplies and properties, registers local descriptors, caches/polls values, handles property writes, and reacts to Greybus update events.

## Important APIs/Data Structures
- `struct gb_power_supply_prop` maps one Greybus property to a Linux `power_supply_property` with cached values and writeability.
- `struct gb_power_supply` stores per-supply identity, descriptor, strings, property arrays, cache/update state, delayed work, PM state, and lock.
- `struct gb_power_supplies` owns the connection and array of supplies.
- `psy_props_changes` defines properties that trigger change notification and optional PM behavior.
- Power-supply callbacks: `get_property()`, `set_property()`, and `property_is_writeable()`.

## Control Flow
Probe requires one power-supply CPort, creates a connection, enables TX-only, discovers supply count, fetches each supply description and property descriptors, enables full connection, registers each `power_supply`, starts delayed polling work, and drops runtime PM. `get_property()` refreshes cached values if needed before returning integer or string properties. `set_property()` sends a Greybus set request and updates the local cache on success. Polling refreshes properties, detects significant changes, notifies the power-supply core, and backs off the interval up to 30 seconds. Incoming update events invalidate the cache and trigger status update under the supplies lock. Disconnect disables/destroys the connection, cancels work, unregisters supplies, and frees allocated state.

## Dependencies
- Linux power_supply core, delayed work, mutex, jiffies, and Greybus APIs.
- Greybus Power Supply protocol definitions from `<linux/greybus.h>`.

## Integration Points
- Registers as Greybus driver `power_supply` for `GREYBUS_CLASS_POWER_SUPPLY`.
- Converts many Greybus property ids to Linux `POWER_SUPPLY_PROP_*` values.
- Keeps bundle runtime PM active while status is charging through `gb_power_supply_state_change()`.

## Risks
- `PROP_MAX` string duplication assumes remote strings fit or are safely truncated by `kstrndup()`.
- Unsupported Greybus properties are dropped, reducing `properties_count` while preserving descriptor iteration with an offset counter.
- `_gb_power_supply_property_get()` logs errors but returns `0`, which may hide missing property lookup failures from callers.
- Polling, event handling, cache invalidation, and disconnect rely on `update_interval` and locks to avoid use-after-release.

## Test/Build Signals
- Build should cover kernels where optional power-supply properties are unavailable and mapped to `-1`.
- Runtime tests should cover supply discovery, unsupported property filtering, unique name generation, cached get, set/writeability, update events, polling backoff, charging PM reference behavior, and disconnect cleanup.
