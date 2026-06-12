# Research: sources/linux/drivers/staging/greybus/bootrom.c

## Purpose
`bootrom.c` implements the Greybus Bootrom class driver. It negotiates bootrom protocol version, serves stage-2 firmware size and chunks to a module, handles ready-to-boot, applies an ES2 VID/PID fixup, and tracks request timeouts.

## Important APIs/data structures
- `struct gb_bootrom` stores connection, current firmware, protocol version, expected next request, delayed timeout work, and a firmware mutex.
- `enum next_request_type` tracks expected firmware-size, get-firmware, ready-to-boot, and mode-switch phases.
- Registers a `greybus_driver` named `bootrom` matching `GREYBUS_CLASS_BOOTROM`.

## Control flow
Probe validates a single bootrom CPort, creates the connection with a request handler, enables TX, negotiates version, optionally fixes VID/PID, enables the full connection, schedules a firmware-size timeout, and sends `AP_READY`. Request handling cancels the current timeout, validates payload size, serves firmware size or chunk responses, and schedules the next expected timeout. Ready-to-boot schedules a longer mode-switch timeout. Disconnect disables the connection, cancels timeout work, releases firmware, destroys the connection, and frees state.

## Dependencies
Depends on Greybus bundle/connection/operation APIs, firmware loading, delayed work, jiffies, mutexes, endian helpers, and firmware naming constants from `firmware.h`.

## Integration points
The driver binds bootrom-class Greybus bundles during early module boot. It uses interface IDs to form firmware names under the `FW_NAME_PREFIX` convention and updates interface VID/PID for devices with `GB_INTERFACE_QUIRK_NO_GMP_IDS`.

## Risks
In `gb_bootrom_get_firmware()`, the `queue_work` logic can reference `fw`, `offset`, and `size` after early validation failures before they are initialized, making error handling fragile. Timeout handling frees firmware but does not power off the module. Firmware naming is hard-coded to stage 2 and a specific suffix. The ES2 VID/PID fixup is intentionally racy with sysfs/uevent visibility.

## Test/build signals
Runtime signals include protocol version negotiation, firmware file request logs, chunk responses, timeout logs for missing next requests, `AP_READY sent`, and disconnect cleanup. Build signals are `gb-bootrom.o` selected by `CONFIG_GREYBUS_BOOTROM`.
