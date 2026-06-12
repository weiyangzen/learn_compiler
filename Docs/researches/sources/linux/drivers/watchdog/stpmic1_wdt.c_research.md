# Research: sources/linux/drivers/watchdog/stpmic1_wdt.c

## Purpose
This platform driver exposes the STPMIC1 PMIC watchdog through the watchdog framework. It uses the parent PMIC regmap to start, stop, ping, and program the watchdog timer register.

## Important APIs/data structures
`struct stpmic1_wdt` stores the parent `struct stpmic1` and embedded `watchdog_device`. Operations are `pmic_wdt_start()`, `pmic_wdt_stop()`, `pmic_wdt_ping()`, and `pmic_wdt_set_timeout()`. Register bits are `WDT_START`, `WDT_PING`, and the `WCHDG_CR`/`WCHDG_TIMER_CR` registers supplied by the PMIC header.

## Control flow
Probe requires a parent device and parent driver data, allocates watchdog state, initializes timeout bounds and default, applies firmware timeout, sets nowayout, stores drvdata, and registers through devm. Start sets the watchdog start bit; stop clears it; ping toggles the ping bit; set-timeout writes `timeout - 1` because the PMIC register encodes timeout as value plus one.

## Dependencies
The file depends on the STPMIC1 MFD core, parent regmap, platform devices, OF matching, and watchdog core.

## Integration points
It matches `st,stpmic1-wdt` and is expected to be instantiated as an MFD child of the STPMIC1 device. Watchdog registration is resource-managed.

## Risks
Probe fails if parent driver data is missing. Timeout programming assumes a simple `timeout - 1` encoding across the entire 1..256 second range. Nowayout is module controlled, but hardware policy may also be constrained by PMIC behavior outside this file.

## Test/build signals
Build should validate STPMIC1 register definitions and regmap APIs. Runtime tests should cover missing parent, timeout boundary values 1 and 256, start/stop/ping regmap updates, firmware timeout override, and devm unregister behavior.
