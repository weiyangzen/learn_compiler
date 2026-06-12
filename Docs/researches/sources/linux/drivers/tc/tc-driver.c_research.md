# Research: sources/linux/drivers/tc/tc-driver.c

## Purpose
`tc-driver.c` provides the Linux driver-core integration for TURBOchannel drivers. It registers the `tc` bus type, exposes helper functions to register/unregister `struct tc_driver`, and matches TC devices against driver ID tables.

## Important APIs/data structures
Exported APIs are `tc_register_driver()` and `tc_unregister_driver()`, thin wrappers over `driver_register()` and `driver_unregister()`. `tc_match_device()` compares `struct tc_dev` name/vendor strings against a driver's `struct tc_device_id` table. `tc_bus_type` is the exported `struct bus_type` with name `"tc"` and `.match = tc_bus_match`.

## Control flow
At `postcore_initcall`, `tc_driver_init()` registers the bus type. Later, TC drivers register their embedded generic driver. During driver binding, `tc_bus_match()` converts generic device/driver pointers with `to_tc_dev()` and `to_tc_driver()`, scans the ID table, and returns 1 only when both name and vendor strings match.

## Dependencies
This file depends on `<linux/tc.h>` for TC device, driver, and ID definitions, plus generic init/module/driver-core support. It does not perform bus enumeration; that lives in `tc.c`.

## Integration points
`tc.c` assigns `tdev->dev.bus = &tc_bus_type` before registering discovered devices, so those devices bind through this bus. TC device drivers call the exported registration helpers. The name/vendor string match uses ROM data filled by `tc.c`.

## Risks
Matching is exact and string-based; malformed or unterminated names would prevent binding, though `tc.c` explicitly null-terminates its fixed-size fields. The function comment has a typo in "earch", but it has no behavioral impact. The bus has only `.match`, with no custom probe/remove methods, relying on generic driver methods embedded in `struct tc_driver`.

## Test/build signals
Build success exports `tc_bus_type` and driver registration helpers. Runtime signals are successful `bus_register("tc")`, discovered `tc_dev` devices registering on that bus, and drivers binding when ID table vendor/name pairs match.
