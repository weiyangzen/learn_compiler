# Research: sources/linux/tools/lib/thermal/thermal.c

## Purpose
Provides high-level libthermal lifecycle, discovery, lookup, and sentinel-array iteration helpers.

## Important APIs/Data Structures
Exports `for_each_thermal_threshold()`, `for_each_thermal_cdev()`, `for_each_thermal_trip()`, `for_each_thermal_zone()`, `thermal_zone_find_by_name()`, `thermal_zone_find_by_id()`, `thermal_zone_discover()`, `thermal_init()`, and `thermal_exit()`.

## Control Flow
Iterators walk arrays until sentinels (`INT_MAX` for thresholds, `-1` ids for others) and OR callback return values. Discovery gets zone list, then for each zone fetches trips, thresholds, and governor. Init allocates a handler, stores ops, initializes events, sampling, and command channels. Exit tears all three down and frees the handler.

## Dependencies
Includes `<thermal.h>` and `thermal_nl.h`; uses command/event/sampling APIs from sibling files.

## Integration Points
This is the main convenience layer for applications that do not want to call individual netlink commands manually.

## Risks
`thermal_init()` does not unwind already initialized channels on later init failure. `thermal_exit()` assumes all subchannels are valid and `th` is non-NULL. Discovery leaks or returns NULL without freeing partially populated zone arrays on later per-zone failures.

## Test/Build Signals
Test sentinel iteration, lookup misses/hits, discovery success/failure, init failure at each stage with cleanup expectations, and exit on fully initialized handlers.
