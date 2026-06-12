# Research: sources/linux/drivers/watchdog/wm8350_wdt.c

## Purpose
`wm8350_wdt.c` implements a generic watchdog-core driver for the WM8350 PMIC watchdog.

## Important APIs/data structures
The driver uses a single static `watchdog_device` named `wm8350_wdt`, a global `wdt_mutex`, and timeout map `wm8350_wdt_cfgs[]` for 1, 2, and 4 second settings. Watchdog ops are `wm8350_wdt_start()`, `wm8350_wdt_stop()`, `wm8350_wdt_ping()`, and `wm8350_wdt_set_timeout()`.

## Control flow
Probe retrieves the WM8350 parent data, applies nowayout and driver data, sets the parent device, programs the default 4 second timeout, and registers the watchdog with devm. Set_timeout unlocks protected registers, updates the timeout mask in `WM8350_SYSTEM_CONTROL_2`, relocks, and records the timeout. Start sets watchdog mode bits, stop clears them, and ping rewrites the system-control register to reset the watchdog.

## Dependencies
The file depends on the WM8350 MFD core register API, platform device binding, watchdog core, and module parameters.

## Integration points
It binds as `wm8350-wdt` under an MFD-provided platform device. Userspace uses the standard watchdog device and ioctl/sysfs interfaces supplied by the core.

## Risks
The watchdog device is static, so the implementation assumes a single WM8350 watchdog instance. Timeout support is limited to exact table values. Register unlock/write/lock sequences lack detailed error handling for unlock failure because `wm8350_reg_unlock()` return value is ignored. Ping rewrites the existing register value, relying on PMIC semantics.

## Test/build signals
Build requires WM8350 MFD support and watchdog core. Runtime tests should cover probe with missing driver data, the three valid timeouts and invalid values, start/stop/ping register writes, and nowayout behavior through the generic core.
