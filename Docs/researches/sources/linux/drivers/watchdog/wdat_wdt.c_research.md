# Research: sources/linux/drivers/watchdog/wdat_wdt.c

## Purpose
This file implements the ACPI WDAT watchdog driver. It parses firmware-provided watchdog instruction tables, maps their resources, translates watchdog operations into WDAT action sequences, and registers a standard watchdog device.

## Important APIs/data structures
`struct wdat_wdt` holds the platform device, embedded `watchdog_device`, hardware period, sleep behavior flags, and an action-indexed array of instruction lists. `struct wdat_instruction` stores one ACPI WDAT table entry, its mapped register pointer, and list node. Watchdog ops include start, stop, ping, set_timeout, and optionally get_timeleft.

## Control flow
Probe obtains the ACPI WDAT table, validates timer period and count bounds, maps platform resources, converts table entries into action lists, detects optional countdown support, reads/clears boot status, detects running state, enables reboot-on-expiry, sets an initial timeout, and registers the watchdog. Action execution walks the instruction list and performs read/write/countdown operations with mask, bit offset, and preserve handling. Suspend either stops or pings depending on firmware sleep behavior; resume may reprogram firmware state before restarting.

## Dependencies
The driver depends on ACPI WDAT table definitions, platform resources, I/O memory or I/O port mapping, watchdog core APIs, and PM noirq suspend/resume hooks. It uses `acpi_get_table()`/`acpi_put_table()`, ACPI action constants, and devm resource management.

## Integration points
It binds to the `wdat_wdt` platform device created from ACPI. Userspace sees a normal watchdog device supporting timeout, keepalive, magic close, boot status, and optional time-left. Firmware supplies the actual register programming recipe.

## Risks
Firmware table correctness is critical; invalid resource ranges, access widths, masks, or action sequences can break the driver or watchdog programming. Timeouts convert seconds to WDAT periods, so period/count overflow or truncation must be watched. Suspend/resume behavior depends on firmware accurately advertising whether the watchdog stops in sleep states.

## Test/build signals
Build requires ACPI and watchdog support. Test on systems with WDAT tables by validating probe, timeout setting, ping, stop/start, boot status clearing, time-left if present, and S0ix/S3 resume paths. ACPI table fuzzing or fault injection should cover unsupported address spaces, missing actions, and bad resource mappings.
