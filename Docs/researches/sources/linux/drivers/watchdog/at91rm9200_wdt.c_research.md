# Research: sources/linux/drivers/watchdog/at91rm9200_wdt.c

## Purpose
This legacy driver supports the watchdog embedded in the Atmel AT91RM9200 system timer block. It exposes `/dev/watchdog` through a miscdevice and uses a syscon regmap from the parent system timer device.

## Important APIs/Data Structures
Important routines are `at91_wdt_start()`, `at91_wdt_stop()`, `at91_wdt_reload()`, `at91_wdt_settimeout()`, `at91_wdt_open()`, `at91_wdt_close()`, `at91_wdt_write()`, `at91_wdt_ioctl()`, `at91rm9200_restart()`, and platform probe/remove/shutdown/suspend/resume functions. Global state includes `regmap_st`, `wdt_time`, `nowayout`, and `at91wdt_busy`.

## Control Flow
Module init validates `wdt_time` against the 1 to 256 second range and registers the platform driver. Probe gets the parent syscon regmap, registers `/dev/watchdog`, and registers a restart handler. Open starts the watchdog; writes reload it; ioctls manage enable/disable, keepalive, and timeout; close stops it only if nowayout is false. Restart programs system-timer watchdog mode with reset/external enable and reloads, then waits for reset. Suspend/shutdown stop the watchdog, and resume restarts if it was open.

## Dependencies
The driver depends on syscon/regmap access to Atmel system timer registers, platform/OF probing, miscdevice registration, restart handlers, delay helpers, user-copy helpers, and legacy watchdog ioctl constants.

## Integration Points
It is selected by `AT91RM9200_WATCHDOG` and built as `at91rm9200_wdt.o`. It matches `"atmel,at91rm9200-wdt"` and integrates with userspace via the legacy miscdevice rather than the watchdog core.

## Risks
The driver stores the regmap globally and supports a single instance. It has no magic-close handling; close behavior is controlled only by `nowayout`. System timer watchdog timeout calculation assumes slow clock divided to 256 Hz. Suspend/shutdown stopping can conflict with policies that expect watchdog continuity.

## Test/Build Signals
Build signals include `SOC_AT91RM9200 && MFD_SYSCON` or compile-test coverage. Runtime signals include successful parent syscon lookup, miscdevice registration, restart handler priority 192 registration, `WDIOC_SETTIMEOUT` restarting with the new value, and resume restarting only when `at91wdt_busy` is set.
