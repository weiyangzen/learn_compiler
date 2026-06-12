# Research: sources/linux/drivers/rtc/rtc-wm8350.c

## Purpose
This file implements the RTC driver for the Wolfson WM8350 PMIC. It supports calendar time, wildcard-capable alarms, update/alarm IRQ handling, and wakeup behavior.

## Important APIs/Data Structures
- The driver uses `struct wm8350` and its embedded `wm8350_rtc` storage from the MFD core rather than allocating a private wrapper.
- `wm8350_rtc_ops` provides time, alarm, and alarm IRQ callbacks.
- Register field macros from `linux/mfd/wm8350/rtc.h` encode seconds/minutes, hour/day, date/month, year, alarm masks, and control/status bits.
- Retry constants bound time/alarm stop/start confirmation loops.

## Control Flow
Probe rejects unsupported RTC BCD and 12-hour modes, enables RTC ticking under the PMIC register lock if needed, clears a stopped/set state if present, initializes wakeup, registers the RTC, registers the seconds IRQ, masks the seconds IRQ, and registers the alarm IRQ. Time reads block-read four RTC registers twice until stable, then decode fields and compute `tm_yday`. Time writes set `RTC_SET`, wait for stop confirmation, block-write four fields, then clear `RTC_SET` to restart. Alarm reads decode wildcard values as `-1` and derive enabled state from `ALMSTS`. Alarm writes stop the alarm, encode either concrete values or wildcard masks, write three alarm registers, and restart if requested. The alarm IRQ reports `RTC_AF` and disables the alarm to maintain one-shot semantics; the seconds IRQ reports `RTC_UF`.

## Dependencies
The file depends on WM8350 MFD core/RTC headers, PMIC register lock/unlock helpers, PMIC IRQ registration/masking/freeing, RTC core, platform device registration, and PM sleep hooks.

## Integration Points
The platform driver name and alias are `"wm8350-rtc"`. It interacts with the parent MFD's `wm8350->rtc` members and PMIC interrupt domain. The RTC core sees standard time/alarm behavior; wildcard alarm support is represented through `-1` fields.

## Risks
Alarm enabled state is inferred from hardware status and partly from `wm8350->rtc.alarm_enabled`; keeping those aligned is important for resume. The driver explicitly does not support BCD or 12-hour hardware modes. Stop/start polling can timeout and leave the RTC or alarm path disabled. Wildcard alarm handling must preserve one-shot behavior after interrupt.

## Test/Build Signals
Build requires WM8350 MFD support. Runtime signals include rejection of unsupported control modes, successful tick enable, stable double-read, successful set/clear of RTC_SET and RTC_ALMSET, seconds IRQ masking, alarm IRQ delivery, and suspend/resume wakealarm restore behavior.
