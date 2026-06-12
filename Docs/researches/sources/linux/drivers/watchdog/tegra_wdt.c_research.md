# Research: sources/linux/drivers/watchdog/tegra_wdt.c

## Purpose
This driver configures the watchdog integrated into NVIDIA Tegra timer hardware. It pairs watchdog ID 0 with timer 5, programs a periodic 1 MHz timer period, and uses the watchdog framework for user operations.

## Important APIs/data structures
`struct tegra_wdt` stores the watchdog device and two derived register bases: watchdog registers and timer registers. Operations are `tegra_wdt_start()`, `tegra_wdt_stop()`, `tegra_wdt_ping()`, `tegra_wdt_set_timeout()`, and `tegra_wdt_get_timeleft()`.

## Control flow
Probe maps the timer register block, allocates state, offsets the mapped base to watchdog and timer sub-blocks, initializes watchdog bounds from 1 to 255 seconds, sets drvdata and nowayout, enables stop-on-unregister, and registers with devm. Start programs the timer period as one quarter second because reset occurs on the fourth expiration, configures watchdog period/reset, and starts the counter. Timeout changes restart active hardware.

## Dependencies
The driver depends on platform MMIO resources, OF matching, PM sleep ops, and watchdog core.

## Integration points
It matches `nvidia,tegra30-timer`, so it attaches to the timer node rather than a separate watchdog node. Suspend stops active watchdogs and resume restarts them if still active.

## Risks
The driver hard-codes timer 5 as unused by clocksource; platform changes could invalidate that assumption. Timeleft math depends on the four-expiration model. Stop requires writing the unlock pattern before disabling.

## Test/build signals
Build should cover OF platform driver and PM ops. Runtime tests should validate timeout boundaries, active timeout restart, timeleft calculation from count/expiration fields, suspend/resume, and coexistence with the Tegra timer/clocksource driver.
