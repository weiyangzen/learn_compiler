# Research: sources/linux/drivers/watchdog/cgbc_wdt.c

## Purpose
This file implements a watchdog driver for the Congatec Board Controller. The hardware is controlled by command packets sent to the parent CGBC MFD device rather than by direct MMIO or I/O-port access.

## Important APIs/data structures
`struct cgbc_wdt_data` stores the parent `struct cgbc_device_data` and embedded watchdog device. `struct cgbc_wdt_cmd_cfg` is the packed 15-byte command payload used for configuration and disable commands. `cgbc_wdt_ops` supplies start, stop, ping, set_timeout, and set_pretimeout.

## Control flow
Probe obtains the parent controller data, initializes watchdog limits and policy, applies module timeout and pretimeout values, and registers the watchdog. Start converts the watchdog timeout and pretimeout into millisecond fields, encodes one-stage reset or two-stage SMI-then-reset action, and calls `cgbc_command`. Stop sends a disable configuration command. Ping sends the trigger command. Timeout changes restart the hardware if the watchdog is active.

## Dependencies
The driver depends on the CGBC MFD API, platform devices, watchdog core, Linux limits, and packed-structure layout enforced by `static_assert`.

## Integration points
It binds as platform driver `cgbc-wdt` under a CGBC parent. It exposes watchdog pretimeout support through `WDIOF_PRETIMEOUT` and stores staged timeout values in the watchdog core fields.

## Risks
The command payload uses three-byte little-endian timeout fields, so maximum timeout is constrained by `(U32_MAX >> 8) / 1000`. If a new timeout is lower than the existing pretimeout, pretimeout is silently reset to zero. Errors from the controller command path directly affect watchdog operations.

## Test/build signals
Build requires `linux/mfd/cgbc.h`. Runtime testing should cover start with and without pretimeout, keepalive command delivery, active timeout and pretimeout changes, stop behavior, and boundary values near the maximum timeout.
