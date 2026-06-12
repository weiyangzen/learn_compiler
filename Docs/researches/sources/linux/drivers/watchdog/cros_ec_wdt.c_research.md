# Research: sources/linux/drivers/watchdog/cros_ec_wdt.c

## Purpose
This file implements a ChromeOS EC-backed watchdog driver using the EC hang-detect command. The application processor watchdog state is stored and enforced by the embedded controller.

## Important APIs/data structures
`union cros_ec_wdt_data` overlays EC hang-detect request and response payloads. `cros_ec_wdt_send_cmd` builds a `struct cros_ec_command` using `DEFINE_RAW_FLEX` and sends `EC_CMD_HANG_DETECT`. Watchdog ops include ping, start, stop, and set_timeout.

## Control flow
Probe gets the parent `cros_ec_dev`, queries hang-detect status, maps EC watchdog boot reset into `WDIOF_CARDRESET`, clears the EC boot status, initializes watchdog limits from EC command constants, and registers the watchdog. Start sends `SET_TIMEOUT` with the current timeout. Ping sends `RELOAD`. Stop sends `CANCEL`. Set_timeout updates the watchdog timeout and rolls back if EC programming fails. Suspend stops an active watchdog, and resume starts it again.

## Dependencies
The driver depends on ChromeOS EC protocol headers, platform data from the EC parent, watchdog core, platform driver suspend/resume hooks, and EC command transfer support.

## Integration points
It binds through platform id `cros-ec-wdt`. The driver uses watchdog core stop-on-reboot and stop-on-unregister helpers, but does not define a nowayout module parameter locally.

## Risks
EC command failure directly prevents watchdog operation. Suspend stops the watchdog if active, which assumes EC-side hang detection should not persist through system suspend. The command buffer always copies a response after transfer; correctness depends on EC transfer filling the expected data for status queries.

## Test/build signals
Build requires ChromeOS EC command definitions including hang-detect constants. Runtime checks should cover EC status retrieval, bootstatus clearing, timeout rollback on failed start, suspend/resume active transitions, and `/dev/watchdog` keepalive behavior.
