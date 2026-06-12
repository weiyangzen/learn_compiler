# Research: sources/linux/include/linux/mfd/wm8350/rtc.h

## Purpose
This header defines WM8350 RTC and alarm register addresses, masks, shifts, symbolic date/time values, control bits, tick-control fields, RTC interrupt numbers, and the RTC child state structure.

## Important APIs/Data Structures
There are no function prototypes. The macro API covers seconds/minutes, hours/day, date/month, year, alarm seconds/minutes, alarm hours/day, alarm date/month, RTC time control, and RTC tick control. It provides both numeric month/day values and BCD encodings for month fields, plus `-1` "don't care" constants for alarm fields.

`struct wm8350_rtc` stores the RTC platform device, `struct rtc_device *rtc`, and suspend/resume state flags `alarm_enabled` and `update_enabled`. IRQ constants define periodic, seconds, and alarm events.

## Control Flow
The header has no implementation. Expected runtime flow is that the RTC driver reads packed date/time registers using masks and shifts, optionally handles BCD or binary mode based on `WM8350_RTC_BCD`, stops or sets the clock with `WM8350_RTC_SET`, programs alarm fields with optional don't-care values, then enables periodic/update/alarm interrupts through the core IRQ path.

## Dependencies
It includes `<linux/platform_device.h>`. It references `struct rtc_device` without defining it here, relying on the RTC driver source to include the RTC subsystem headers.

## Integration Points
The RTC child integrates with the Linux RTC class, WM8350 core IRQ helpers, platform-device registration, suspend/resume handling, and tick/clock configuration shared with PMIC oscillator state.

## Risks
The hardware supports binary and BCD modes, and month constants include both forms; mixing them will produce wrong dates. Alarm don't-care values are negative sentinel values, not encoded register fields, so the implementation must translate them safely. 12-hour mode requires handling the HPM AM/PM bit.

## Test/Build Signals
Build signals include RTC driver compilation with this header. Runtime signals include correct date/time read-write round trips, alarm programming and wake behavior, periodic/seconds IRQ delivery, suspend/resume preserving enabled state, and correct handling of BCD versus binary mode.
