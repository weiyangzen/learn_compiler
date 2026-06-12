# Research: sources/linux/drivers/watchdog/txx9wdt.c

## Purpose
This platform driver supports TXx9 SoC hardware watchdog timers. It programs TXx9 timer registers using the IMBUS clock and exposes start, stop, ping, and timeout changes through watchdog core.

## Important APIs/data structures
Global state includes mapped `txx9wdt_reg`, `txx9_imclk`, and `txx9_lock`. `WD_TIMER_CLK` and `WD_MAX_TIMEOUT` derive from the clock rate and TXx9 timer width. The global `txx9wdt` watchdog device uses callbacks `txx9wdt_start()`, `txx9wdt_stop()`, `txx9wdt_ping()`, and `txx9wdt_set_timeout()`.

## Control flow
Probe gets and enables `imbus_clk`, maps timer registers, clamps timeout, initializes watchdog bounds, sets nowayout, and registers the watchdog. Start writes compare, divider, status clear, timer control watchdog mode, and watchdog timer control. Ping writes interrupt-enable/clear bits. Stop disables watchdog mode and the timer. Remove unregisters and releases the clock; shutdown stops hardware.

## Dependencies
The driver depends on TXx9 timer register definitions from `asm/txx9tmr.h`, clock APIs, platform MMIO mapping, raw MMIO accessors, and watchdog core.

## Integration points
It binds as platform driver `txx9wdt` and uses a global single watchdog device. The clock is fetched by global name `imbus_clk`, not by device-managed lookup.

## Risks
Global state prevents multiple instances. `txx9wdt_set_timeout()` always stop/starts, even if inactive. `WD_MAX_TIMEOUT` is clock-dependent and used in log output with `%ld`, so type assumptions should be watched.

## Test/build signals
Build requires TXx9 architecture headers. Runtime tests should cover missing/enabling clock failures, invalid timeout fallback, register programming sequence, active and inactive timeout changes, remove cleanup, and shutdown stop.
