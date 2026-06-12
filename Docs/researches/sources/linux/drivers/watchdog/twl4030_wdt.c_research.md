# Research: sources/linux/drivers/watchdog/twl4030_wdt.c

## Purpose
This driver exposes the TWL4030 PM receiver watchdog. It writes the watchdog configuration byte through the TWL I2C helper and registers a simple watchdog device with 1 to 30 second timeout range.

## Important APIs/data structures
The important helper is `twl4030_wdt_write()`, which writes to `TWL4030_WATCHDOG_CFG_REG_OFFS` in `TWL_MODULE_PM_RECEIVER`. Callbacks are start, stop, and set-timeout. The watchdog device is allocated per platform device in probe.

## Control flow
Probe allocates a watchdog device, initializes info/ops/range/default/parent, applies nowayout, stores platform drvdata, stops the watchdog for a known state, and registers with devm. Start writes `timeout + 1`; stop writes zero; set-timeout only updates `wdt->timeout`. Suspend stops active watchdogs and resume restarts them.

## Dependencies
The driver depends on the TWL MFD I2C interface, platform driver APIs, OF matching, and watchdog core.

## Integration points
It matches `ti,twl4030-wdt` and is normally instantiated as a child of the TWL4030 MFD. It exposes platform alias `twl4030_wdt`.

## Risks
There is no explicit ping callback even though keepalive is advertised; core behavior must route keepalive through start or equivalent. Timeout writes are delayed until start/resume, so setting timeout while running depends on watchdog core semantics. I2C write failures propagate from start/stop.

## Test/build signals
Build should cover TWL MFD symbols and PM callback signatures. Runtime tests should cover initial stop, timeout boundaries, I2C write errors, suspend/resume active state, and nowayout behavior.
