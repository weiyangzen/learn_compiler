# Research: sources/linux/drivers/watchdog/sunplus_wdt.c

## Purpose
This driver controls the Sunplus SP7021 watchdog. It programs a simple control/count register pair, manages clock and shared reset resources, and provides a restart handler through watchdog core.

## Important APIs/data structures
`struct sp_wdt_priv` stores the watchdog device, mapped base, clock, and shared reset control. Operations include `sp_wdt_start()`, `sp_wdt_stop()`, `sp_wdt_ping()`, `sp_wdt_get_timeleft()`, and `sp_wdt_restart()`. Control keys include `WDT_STOP`, `WDT_RESUME`, `WDT_UNLOCK`, `WDT_LOCK`, and `WDT_CONMAX`.

## Control flow
Probe allocates state, enables the clock, gets and deasserts the shared reset, installs a devm action to assert reset on teardown, maps registers, initializes watchdog limits and default timeout, applies firmware/module timeout, sets nowayout and stop-on-reboot, sets restart priority 128, and registers with devm. Ping either writes `WDT_CONMAX` for too-large hardware heartbeat or writes a calculated count under unlock/lock. Restart forces a one-count watchdog reset.

## Dependencies
The driver depends on platform MMIO resources, clocks, reset controls, watchdog core, and OF match metadata.

## Integration points
It matches `sunplus,sp7021-wdt`, uses `devm_watchdog_register_device()`, and registers watchdog restart priority for system restart fallback.

## Risks
`sp_wdt_get_timeleft()` returns raw counter-derived ticks shifted back, not divided by `STC_CLK`, so callers may not receive seconds. The watchdog advertises no `.set_timeout`; timeout changes rely on core behavior and ping/start using `wdev->timeout`. Hardware maximum heartbeat is 11 seconds, so longer logical timeouts depend on core ping management.

## Test/build signals
Build should cover clock/reset APIs. Runtime tests should verify reset deassert/assert cleanup, restart behavior, long timeout handling through `max_hw_heartbeat_ms`, raw timeleft semantics, and start/stop/ping register writes.
