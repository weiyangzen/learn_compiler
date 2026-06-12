# Research: sources/linux/drivers/thermal/thermal_thresholds.h

## Purpose
This header defines the thermal threshold list entry and declares threshold lifecycle, mutation, handling, and enumeration helpers.

## Important APIs/Data Structures
`struct user_threshold` contains `temperature`, `direction`, and `list_node`. Declared APIs are `thermal_thresholds_init()`, `thermal_thresholds_exit()`, `thermal_thresholds_handle()`, `thermal_thresholds_flush()`, `thermal_thresholds_add()`, `thermal_thresholds_delete()`, and `thermal_thresholds_for_each()`.

## Control Flow
The header itself has no logic. It establishes that callers can initialize per-zone threshold storage, add/delete entries, process updates with low/high boundary outputs, flush all entries, and iterate entries through a callback.

## Dependencies
It includes `linux/list.h` and forward-depends on `struct thermal_zone_device` from thermal core headers included by users.

## Integration Points
Thermal core and netlink threshold command handling share this interface. The data structure is stored in the thermal zone's `user_thresholds` list.

## Risks
The callback API exposes live `struct user_threshold` objects, so callers must respect locking conventions from the implementation. The direction field is an integer bitmask and depends on UAPI direction constants remaining compatible.

## Test/Build Signals
Build signal is successful inclusion from threshold implementation and netlink code. Runtime signal is coherent threshold enumeration and crossing notifications through the implementation.
