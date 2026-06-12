# Research: sources/linux/drivers/thermal/thermal_thresholds.c

## Purpose
This file implements user-defined thermal thresholds attached to a thermal zone. Thresholds can notify userspace on upward, downward, or bidirectional crossings and can tighten hardware trip windows.

## Important APIs/Data Structures
The APIs are `thermal_thresholds_init()`, `thermal_thresholds_exit()`, `thermal_thresholds_flush()`, `thermal_thresholds_handle()`, `thermal_thresholds_add()`, `thermal_thresholds_delete()`, and `thermal_thresholds_for_each()`. The key data structure is `struct user_threshold`, containing temperature, direction bitmask, and list node.

## Control Flow
Initialization creates the zone list. Add either merges direction bits into an existing threshold or allocates a new node and sorts the list by temperature. Delete removes direction bits or frees the node. On zone updates, `thermal_thresholds_handle()` first finds nearest upper and lower threshold boundaries, then compares current and previous zone temperatures to detect crossing direction and emits the matching netlink notification.

## Dependencies
It depends on kernel lists, `list_sort()`, allocation helpers, `thermal_core.h`, netlink threshold notifiers, and `__thermal_zone_device_update()`.

## Integration Points
`thermal_netlink.c` provides user commands that call add/delete/flush and enumerates thresholds through `thermal_thresholds_for_each()`. Thermal zone update logic calls `thermal_thresholds_handle()` while holding the zone lock.

## Risks
All mutating and handle paths require `tz->lock`; missing the lock would race with update or enumeration. Direction merging means deleting one direction from a bidirectional threshold must be exact. Boundary values influence hardware `set_trips()` behavior, so sorting and crossing logic must remain consistent.

## Test/Build Signals
Runtime signals include successful netlink threshold add/delete/get/flush, threshold up/down multicast events when temperatures cross configured values, and updated low/high boundaries during thermal-zone polling.
