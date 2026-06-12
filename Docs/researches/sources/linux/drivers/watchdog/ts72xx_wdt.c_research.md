# Research: sources/linux/drivers/watchdog/ts72xx_wdt.c

## Purpose
This driver controls the external CPLD watchdog found on Technologic Systems TS-72xx boards. It maps separate control and feed registers and exposes start, stop, ping, and timeout selection through watchdog core.

## Important APIs/data structures
`struct ts72xx_wdt_priv` stores mapped control/feed registers, watchdog device, and selected control register value. Timeout constants map requested seconds to hardware control values from 1, 2, 4, and 8 seconds. Main callbacks are start, stop, ping, and `ts72xx_wdt_settimeout()`.

## Control flow
Probe maps resource 0 as control and resource 1 as feed, initializes watchdog metadata and bounds, applies nowayout and module/firmware timeout, stores drvdata, and registers with devm. Start feeds then writes the selected control value. Stop feeds then disables. Setting timeout rounds to supported buckets and restarts the hardware if active.

## Dependencies
The driver depends on platform MMIO resources, OF matching, and watchdog core.

## Integration points
It matches `technologic,ts7200-wdt` and registers as platform driver `ts72xx-wdt`. It uses `max_hw_heartbeat_ms = 8000` to describe the hardware's largest heartbeat interval.

## Risks
`max_hw_heartbeat_ms` allows larger logical timeouts than the hardware bucket, making core-managed ping behavior important. The default timeout is 30 seconds but hardware is bucketed to 8 seconds when programmed. Missing either MMIO resource aborts probe.

## Test/build signals
Build should validate OF table and resource mapping. Runtime tests should cover timeout bucket selection, active restart on timeout change, start/stop/feed ordering, resource failures, and long logical timeout handling.
