# Research: sources/linux/drivers/watchdog/db8500_wdt.c

## Purpose
This file implements the DB8500 watchdog using ST-Ericsson PRCMU firmware calls for A9 watchdog control. It exposes a single static watchdog-core device.

## Important APIs/data structures
The global `db8500_wdt` is the watchdog device. Operations call `prcmu_enable_a9wdog`, `prcmu_disable_a9wdog`, `prcmu_kick_a9wdog`, `prcmu_load_a9wdog`, and `prcmu_config_a9wdog`.

## Control flow
Probe sets the parent device, applies nowayout, disables automatic off-on-sleep for CPU1, loads the initial timeout in milliseconds, registers the watchdog, and logs initialization. Start, stop, and keepalive map directly to PRCMU calls. Set_timeout stops, reloads, and restarts the watchdog. Suspend and resume reconfigure PRCMU sleep behavior and reload/restart an active watchdog.

## Dependencies
The driver depends on the DBx500 PRCMU MFD API, platform devices, module parameters, and watchdog core.

## Integration points
It binds as platform driver `db8500_wdt`. Timeout is held in a module-global variable and the static watchdog device is registered with `devm_watchdog_register_device`.

## Risks
`db8500_wdt_set_timeout` does not update `wdd->timeout` or the global `timeout`, which may make user-visible timeout state stale. Probe resets the timeout module variable to 600 seconds regardless of the parameter's initial value. Minimum timeout is zero, which is unusual for watchdog core semantics.

## Test/build signals
Build requires PRCMU symbols. Runtime checks should verify PRCMU calls on start/stop/ping, set_timeout user-visible state, suspend/resume when active, and behavior with nowayout enabled.
