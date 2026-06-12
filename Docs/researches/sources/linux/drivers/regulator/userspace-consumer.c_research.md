# Research: sources/linux/drivers/regulator/userspace-consumer.c

## Purpose
This file implements a platform driver that exposes one or more regulator supplies to userspace through sysfs. It is a controlled consumer endpoint, allowing userspace to query a display name and enable or disable the supply bundle.

## Important APIs and Data Structures
- `struct userspace_consumer_data` stores the optional display name, lock, enabled state, autoswitch policy, and bulk supply array.
- Sysfs attributes `name` and `state` are grouped in `attr_group`.
- `state_store()` parses `enabled`, `disabled`, `1`, and `0` and calls regulator bulk enable/disable.
- `regulator_userspace_consumer_probe()` supports both platform data and a DT fallback supply named `vout`.

## Control Flow
Probe obtains platform data or synthesizes one for a `regulator-output` DT node. It validates that at least one supply exists, allocates driver data, obtains all supplies exclusively, creates the sysfs group, optionally enables supplies when `init_on` and autoswitching are allowed, reads initial enable state from the first regulator, and records it.

Sysfs writes lock the data structure, compare requested state with cached state, perform a bulk regulator operation if needed, and update the cache only on success. Remove deletes the sysfs group and disables supplies if they are enabled and autoswitching is permitted.

## Dependencies
- Regulator consumer API, especially exclusive bulk supply acquisition.
- Optional `struct regulator_userspace_consumer_data` platform data.
- OF compatible `regulator-output` with a `vout` supply for the DT fallback path.
- Sysfs device attributes and mutex protection.

## Integration Points
- Platform driver name is `reg-userspace-consumer`.
- Userspace interacts through the device's `name` and `state` sysfs files.
- With DT, the node provides a generic output endpoint for a single supply.
- The `no_autoswitch` flag separates user-controlled state from automatic init/remove transitions.

## Risks
- Invalid sysfs input logs an error but still returns `count`, so userspace may treat a rejected write as successful.
- Cached `enabled` state is initialized from only the first supply, which may not represent a mixed bulk state.
- Exclusive regulator acquisition can block other consumers from sharing a rail.
- `no_autoswitch` prevents automatic cleanup, so the hardware state after remove may be intentionally left unchanged.

## Test and Build Signals
- Build requires the regulator consumer API, sysfs, platform device support, and optional OF.
- Sysfs tests should cover accepted and rejected state strings, repeated writes, and concurrent writes.
- Probe tests should cover platform-data and DT fallback paths.
- Remove tests should verify autoswitch and no-autoswitch behavior for enabled supplies.
