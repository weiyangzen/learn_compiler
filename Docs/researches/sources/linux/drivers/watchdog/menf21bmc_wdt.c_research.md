# Research: sources/linux/drivers/watchdog/menf21bmc_wdt.c

## Purpose
Watchdog driver for MEN 14F021P00 BMC-managed hardware. It sends commands to a BMC MFD parent to start, stop, ping, set time, and read reset reason.

## Important APIs/data structures
- `struct menf21bmc_wdt` stores watchdog_device and parent BMC device pointer.
- BMC command constants cover watchdog on/off/trigger/time/state and reset reason.
- `menf21bmc_wdt_ops` implements start, stop, ping, and set_timeout.

## Control flow
Probe allocates state, initializes watchdog limits of 1 to 6553 seconds, reads bootstatus from BMC reset reason, applies nowayout, and registers the watchdog. Start sends watchdog-on. Stop sends watchdog-off with the off magic value. Set-timeout sends the requested time to BMC and stores it. Ping sends trigger. Shutdown stops the watchdog when allowed.

## Dependencies
Depends on MEN F21 BMC parent command API, platform driver infrastructure, watchdog core, and module nowayout parameter.

## Integration points
Binds as platform alias `menf21bmc_wdt` beneath the BMC device. The watchdog core provides userspace ABI while the BMC command protocol controls hardware.

## Risks
All hardware control depends on BMC command success. Timeout range and units must match firmware. Bootstatus interpretation is BMC-specific. Shutdown stop behavior must respect nowayout.

## Test/build signals
Build with MEN BMC support and watchdog core. Runtime tests should verify command return codes for on/off/trigger/time, reset-reason bootstatus, registration, and shutdown cleanup.
