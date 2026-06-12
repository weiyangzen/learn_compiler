# Research: sources/linux/tools/lib/thermal/commands.c

## Purpose
Implements synchronous generic-netlink commands for discovering thermal zones, cooling devices, trips, temperatures, governors, and thresholds.

## Important APIs/Data Structures
Defines thermal netlink attribute policy, command table `thermal_cmds`, `thermal_cmd_ops`, `struct cmd_param`, and public command APIs such as `thermal_cmd_get_tz()`, `thermal_cmd_get_cdev()`, `thermal_cmd_get_trip()`, `thermal_cmd_get_temp()`, threshold add/delete/flush/get, `thermal_cmd_init()`, and `thermal_cmd_exit()`.

## Control Flow
Response handlers parse nested netlink attributes into sentinel-terminated arrays. Public APIs build optional command parameters, allocate a netlink message, encode attributes, send it with `nl_send_msg()`, and let `handle_netlink()` dispatch parsing based on command id. Init connects a command socket, registers/resolves the thermal family, and validates `nlctrl`.

## Dependencies
Uses `<thermal.h>`, `thermal_nl.h`, libnl generic-netlink APIs, thermal UAPI constants, libc allocation and limits headers.

## Integration Points
Called by `thermal.c` discovery and by external libthermal users through the public header.

## Risks
Parsers assume attributes arrive in expected order before writing fields in the current array element. Realloc failure can leak the previous allocation because the result is assigned directly. Command init failures do not clean up partially initialized netlink resources.

## Test/Build Signals
Requires a kernel exposing the thermal generic-netlink family or mocked libnl. Tests should cover empty lists, multiple zones/cdevs/trips/thresholds, id mismatch, encoding failures, and init/exit cleanup.
