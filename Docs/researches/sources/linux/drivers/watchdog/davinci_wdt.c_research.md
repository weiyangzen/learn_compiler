# Research: sources/linux/drivers/watchdog/davinci_wdt.c

## Purpose
This file implements the DaVinci/Keystone watchdog driver for TI SoCs. It programs a 64-bit timer in watchdog mode and exposes it through watchdog core with restart support.

## Important APIs/data structures
`struct davinci_wdt_device` stores the MMIO base, source clock, and embedded watchdog device. Register constants describe timer, period, control, global control, and watchdog-control registers. `davinci_wdt_ops` provides start, stop as ping, ping, get_timeleft, and restart.

## Control flow
Probe allocates state, enables the clock, initializes watchdog limits and nowayout policy, maps MMIO, sets restart priority, and registers the watchdog. Start resets timer state, configures 64-bit watchdog mode, writes the timeout period split across PRD12/PRD34, enables periodic mode, and performs the two watchdog key writes. Ping performs the two service key writes. Restart configures a zero-period watchdog and then writes an invalid key to trigger reset. Time-left reads the 64-bit counter and divides by clock rate unless the timeout flag is set.

## Dependencies
The driver depends on platform resources, OF compatible `ti,davinci-wdt`, common clock framework, MMIO accessors, watchdog core, and 64-bit division support.

## Integration points
It binds as platform driver `davinci-wdt`. `watchdog_set_nowayout(wdd, 1)` forces non-stoppable watchdog behavior regardless of module parameters.

## Risks
The `stop` operation only pings because hardware is treated as nowayout. Timeout programming depends on clock accuracy and 64-bit period math. `get_timeleft` returns zero when clock rate is zero or the watchdog flag indicates expiration.

## Test/build signals
Build requires TI platform clock and watchdog support. Runtime validation should test heartbeat module parameter bounds, key-sequence start/ping, restart reset, and time-left calculations across timer rollover-sensitive values.
