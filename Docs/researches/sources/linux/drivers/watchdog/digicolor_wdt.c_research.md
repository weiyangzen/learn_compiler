# Research: sources/linux/drivers/watchdog/digicolor_wdt.c

## Purpose
This file implements the Conexant Digicolor watchdog timer. It programs a simple timer A control/count register pair and exposes watchdog-core timeout, time-left, and restart functionality.

## Important APIs/data structures
`struct dc_wdt` stores the MMIO base, clock, and spinlock. A static `dc_wdt_wdd` defines watchdog metadata and operations. `dc_wdt_set` performs the locked disable-load-enable sequence.

## Control flow
Probe allocates private state, maps MMIO, obtains the clock, derives max timeout from `U32_MAX / clk_rate`, initializes the static watchdog, sets restart priority, applies optional module timeout, and registers the watchdog. Start loads `timeout * clk_rate`. Stop clears the control register. Set_timeout reloads hardware immediately and updates the watchdog timeout. Restart loads one tick and waits for reset assertion. Time-left reads the count register and divides by clock rate.

## Dependencies
The driver depends on platform resources, OF compatible `cnxt,cx92755-wdt`, common clock framework, MMIO accessors, spinlocks, delay helpers, and watchdog core.

## Integration points
It uses `watchdog_stop_on_reboot` and restart priority 128. The module parameter `timeout` feeds `watchdog_init_timeout`.

## Risks
The watchdog device is static, so multiple instances are not supported cleanly. Clock rate zero would cause division issues and is not explicitly checked. Set_timeout reprograms hardware even when the watchdog may not be active.

## Test/build signals
Build requires OF/platform and clock support. Runtime testing should cover timeout limits derived from clock rate, stop-on-reboot, restart path, and get_timeleft accuracy.
