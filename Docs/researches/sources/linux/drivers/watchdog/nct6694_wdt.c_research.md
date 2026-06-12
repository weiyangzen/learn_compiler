# Research: sources/linux/drivers/watchdog/nct6694_wdt.c

## Purpose
This file implements a watchdog-core driver for the Nuvoton NCT6694 watchdog function exposed through the parent NCT6694 USB/MFD command protocol. It supports up to two watchdog devices, per-device timeout/pretimeout module parameters, time-left reads, and command-based start, stop, and ping.

## Important APIs/data structures
`struct nct6694_wdt_setup` and `struct nct6694_wdt_cmd` describe packed USB command payloads. `union nct6694_wdt_msg` provides a reusable message buffer. `struct nct6694_wdt_data` stores the watchdog, parent `struct nct6694`, message buffer, and allocated watchdog index. `nct6694_wdt_ops` includes start, stop, ping, set-timeout, set-pretimeout, and get-timeleft callbacks.

## Control flow
Probe gets the parent MFD data, allocates a message buffer and watchdog index from the parent IDA, installs devm cleanup for that ID, validates per-index defaults, initializes nowayout and reboot-stop policy, and registers the watchdog. Start sends a setup message with timeout and pretimeout values encoded in milliseconds plus action bits. Stop sends a command payload spelling `WDTC`; ping sends `WDTS`. Timeout and pretimeout setters re-send setup and update core state only after command success. Time-left reads the setup command response and converts countdown milliseconds to seconds.

## Dependencies
The driver depends on the NCT6694 MFD header and `nct6694_read_msg()`/`nct6694_write_msg()`, platform devices created by the parent, IDA allocation, little-endian helpers, and watchdog core.

## Integration points
It integrates as a child platform driver named `nct6694-wdt`. The parent device owns `wdt_ida` and the USB command transport. Watchdog pretimeout is surfaced to userspace as a core capability, while the hardware action fields select GPO behavior.

## Risks
The probe warning says `pretimeout < timeout` while the code checks `timeout < pretimeout`, so the diagnostic text is misleading. The shared message buffer is per-device but not explicitly locked; concurrent watchdog operations could reuse the union payload unless watchdog core serialization is sufficient. Timeout and pretimeout ranges are limited to 1..255 seconds, with millisecond conversion packed into a 24-bit low field plus action in the high byte.

## Test/build signals
Build signals include availability of the NCT6694 MFD API and IDA helpers. Runtime signals include two-device index allocation, correct USB command headers with module 0x07 and per-index selectors, time-left returning countdown seconds, and successful cleanup freeing IDA slots.
