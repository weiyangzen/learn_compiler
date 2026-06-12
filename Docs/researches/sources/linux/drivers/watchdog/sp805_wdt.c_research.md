# Research: sources/linux/drivers/watchdog/sp805_wdt.c

## Purpose
This AMBA driver supports the ARM SP805 watchdog block. It maps SP805 registers, handles optional clocks and resets, computes load values from the clock rate, supports restart handling, and registers with the watchdog framework.

## Important APIs/data structures
`struct sp805_wdt` stores the watchdog device, spinlock, base address, optional clock, effective rate, AMBA device, and cached load value. Key callbacks are `wdt_enable()`, `wdt_disable()`, `wdt_ping()`, `wdt_setload()`, `wdt_timeleft()`, and `wdt_restart()`.

## Control flow
Probe maps AMBA resources, reads optional `clock-frequency`, gets the optional clock, determines rate, deasserts optional reset, initializes watchdog metadata, computes the default timeout load, and detects already-running hardware. If running, it re-enables and marks `WDOG_HW_RUNNING`. Registration follows stop-on-reboot setup. Start enables the clock and writes unlock/load/interrupt-clear/control/lock. Ping reloads and clears interrupt. Stop clears control and disables the clock. Suspend/resume stop or restart active devices.

## Dependencies
The driver depends on AMBA bus matching, MMIO access, clock and reset frameworks, generic device properties, spinlocks, PM ops, math helpers, and watchdog core restart/registration APIs.

## Integration points
It matches AMBA IDs `0x00141805` and `0x001bb824`, registers restart priority 128 through watchdog core, and uses `watchdog_stop_on_unregister()` and `watchdog_stop_on_reboot()`.

## Risks
Timeout math divides by the effective rate and clamps to 32-bit load range; a missing rate aborts probe. The hardware counts twice before reset, so load/timeleft calculations must preserve the two-phase behavior. Clock enable happens on start, so stop/resume paths must stay balanced.

## Test/build signals
Build signals include AMBA driver registration, optional clock/reset APIs, and PM ops. Runtime tests should cover property-provided clock rate, real clock rate, already-running hardware, load clamp boundaries, restart callback, suspend/resume, and clock enable failure.
