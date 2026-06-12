# Research: sources/linux/tools/thermal/thermal-engine/thermal-engine.c

## Purpose
This file implements a thermal monitoring engine based on thermal netlink events. It discovers thermal zones, configures threshold notifications, prints initial zone state, and logs subsequent thermal events.

## Important APIs/Data Structures
Important structures are `struct options`, `struct thermal_data`, and the `struct thermal_ops ops` callback table. Key callbacks include thermal-zone create/delete/enable/disable, trip crossing/add/delete/change, cooling-device add/delete/update, governor change, and threshold add/delete/flush/up/down handlers.

## Control Flow
`main()` parses options, optionally daemonizes, initializes logging, initializes libthermal with callbacks, discovers zones, flushes/adds thresholds for each zone, prints zone/trip/threshold/temp/governor state, initializes the shared mainloop, registers the thermal event fd, and blocks in `mainloop(-1)`. Event callbacks log and sometimes update cached zone fields.

## Dependencies
It depends on `libthermal` (`thermal_init()`, discovery, command and event APIs), `thermal-tools.h` logging/mainloop helpers, libnl through libthermal, syslog, daemonization, and getopt.

## Integration Points
Built by its Makefile as `thermal-engine`. It demonstrates and exercises the thermal netlink library and the local mainloop/logging support library.

## Risks
Several callbacks assume `thermal_zone_find_by_id()` succeeds before dereferencing. `gov_change()` uses `strcpy()` into the governor field, relying on libthermal buffer sizing. Threshold values are hard-coded demonstration values and may not be valid for all zones.

## Test/Build Signals
Build success requires libthermal and libthermal_tools. Runtime success is initial zone logging followed by `Waiting for thermal events ...` and event logs when thermal netlink notifications arrive.
