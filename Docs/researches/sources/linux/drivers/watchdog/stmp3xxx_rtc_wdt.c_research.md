# Research: sources/linux/drivers/watchdog/stmp3xxx_rtc_wdt.c

## Purpose
This driver exposes the RTC-based watchdog in STMP3xxx and i.MX23/i.MX28 systems. It delegates the actual timeout programming to platform data supplied by the RTC parent and registers a generic watchdog device.

## Important APIs/data structures
`stmp3xxx_wdd` is the single watchdog device, initialized with one-second minimum and `UINT_MAX / 1000` maximum. Operations are `wdt_start()`, `wdt_stop()`, and `wdt_set_timeout()`. Driver data is the device pointer, used to fetch `struct stmp3xxx_wdt_pdata` and call `wdt_set_timeout()`.

## Control flow
Probe stores the device as watchdog drvdata, clamps the heartbeat module parameter, sets the parent, registers the watchdog with devm, then registers a reboot notifier. Start writes timeout ticks at a 1 kHz rate through parent platform data. Stop writes zero. Set-timeout updates `wdd->timeout` and immediately restarts hardware with the new value.

## Dependencies
The driver depends on `linux/stmp3xxx_rtc_wdt.h` platform data, platform-device binding from the parent RTC, reboot notifier APIs, PM ops, and watchdog core.

## Integration points
It binds as platform driver `stmp3xxx_rtc_wdt`. The parent device must provide `stmp3xxx_wdt_pdata`; without it, start/stop would dereference invalid platform data. The reboot notifier keeps the watchdog enabled for `SYS_DOWN` but stops on halt and poweroff.

## Risks
The watchdog device is global and single-instance. Reboot notifier registration failure is only warned, not fatal. Because the low-level programming callback is external platform data, correctness depends on the parent RTC implementation.

## Test/build signals
Build requires the STMP3xxx RTC watchdog platform-data header. Runtime tests should cover heartbeat clamping, parent callback invocation, halt/poweroff notifier behavior, suspend/resume for active devices, and unregistering the reboot notifier on remove.
