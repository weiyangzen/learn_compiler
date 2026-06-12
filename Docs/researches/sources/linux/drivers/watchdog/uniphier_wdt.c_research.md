# Research: sources/linux/drivers/watchdog/uniphier_wdt.c

## Purpose
This driver controls the Socionext UniPhier watchdog through a parent syscon regmap. It supports power-of-two timeout periods, counter clear/ping, reset selection, and watchdog start/stop through the watchdog framework.

## Important APIs/data structures
`struct uniphier_wdt_dev` contains the watchdog device and syscon regmap. Low-level helpers `__uniphier_watchdog_start()`, `__uniphier_watchdog_stop()`, and `__uniphier_watchdog_restart()` program `WDTTIMSET`, `WDTRSTSEL`, and `WDTCTRL`. Public callbacks handle start, stop, ping, and set-timeout.

## Control flow
Probe gets the parent OF node and syscon regmap, initializes default/range, applies timeout and nowayout, stops the watchdog, configures reset selection to reset both, and registers with devm. Start rounds the timeout to a power of two, waits for clear status to be idle, writes the period, enables and clears the watchdog, then waits for status. Ping clears and waits for status. Timeout changes restart active hardware.

## Dependencies
The driver depends on OF parent/syscon lookup, regmap polling helpers, bit/log2 helpers, platform driver APIs, and watchdog core.

## Integration points
It matches `socionext,uniphier-wdt`, with the watchdog node expected under a syscon parent. It uses `watchdog_stop_on_reboot()` and devm registration.

## Risks
Timeouts are rounded to powers of two, so requested values may change. Polling timeouts in status transitions can fail start or ping. The info flags include `WDIOF_OVERHEAT`, which may be surprising for a watchdog-only implementation.

## Test/build signals
Build should cover syscon/regmap APIs. Runtime tests should cover parent regmap failure, timeout rounding, poll timeouts on start/ping, reset-selection write failure, active timeout restart, and stop-on-reboot behavior.
