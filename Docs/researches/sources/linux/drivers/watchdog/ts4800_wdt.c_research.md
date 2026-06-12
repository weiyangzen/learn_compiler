# Research: sources/linux/drivers/watchdog/ts4800_wdt.c

## Purpose
This driver supports the Technologic Systems TS-4800 watchdog by writing feed values into a syscon regmap register. The hardware supports only a small set of timeout/feed values, so requests are mapped to the nearest supported entry.

## Important APIs/data structures
`struct ts4800_wdt` stores the watchdog device, syscon regmap, feed offset, and selected feed value. `ts4800_wdt_map` maps supported timeouts to register feed values. Operations are start, stop, and set-timeout.

## Control flow
Probe parses the `syscon` phandle and offset, obtains the syscon regmap, initializes min/max from `ts4800_wdt_map`, applies nowayout and firmware timeout, defaults to maximum if none is selected, maps timeout to feed value, writes disable because the register is write-only, and registers with devm. Start writes the selected feed value; stop writes the disable value.

## Dependencies
The driver depends on OF phandle parsing, syscon/regmap, platform devices, and watchdog core.

## Integration points
It matches `technologic,ts4800-wdt`. The `syscon` property must include both a phandle and register offset; the actual watchdog register belongs to the syscon provider.

## Risks
There is no explicit `.ping`; keepalive behavior depends on watchdog core using start when appropriate or callers restarting through supported operations. The loop in `set_timeout()` only checks entries before `MAX_TIMEOUT_INDEX`, so values above the first entry select the maximum entry by fall-through. The write-only state forces disable-at-probe.

## Test/build signals
Build should cover syscon and OF APIs. Runtime tests should cover missing syscon phandle, missing offset, regmap failure, timeout mapping to 2 or 10 seconds, initial disable, start/stop writes, and nowayout behavior.
