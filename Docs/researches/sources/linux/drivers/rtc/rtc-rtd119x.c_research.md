# Research: sources/linux/drivers/rtc/rtc-rtd119x.c

## Purpose
This file implements an MMIO RTC driver for Realtek RTD129x-family RTC hardware. It provides basic time read and set operations using hardware seconds, minutes, hours, and day-counter registers.

## Important APIs and Data Structures
`struct rtd119x_rtc` holds the mapped register base, clock handle, registered `rtc_device`, and `base_year`. The RTC operations are `rtd119x_rtc_read_time()` and `rtd119x_rtc_set_time()` in `rtd119x_rtc_ops`. Register fields are defined as `RTD_RTCSEC`, `RTD_RTCMIN`, `RTD_RTCHR`, `RTD_RTCDATE1`, `RTD_RTCDATE2`, control, enable, and power bits.

## Control Flow
Probe allocates state, maps the MMIO resource, obtains and enables the clock, powers/resets the RTC if `RTCPWR` is not set, enables counting, and registers the RTC device. Reads sample seconds before and after reading the date fields and retry up to three times if a rollover is observed. The day counter is converted to year, year-day, month, and month-day relative to `base_year`. Setting time converts `tm_yday` into a day count, disables the RTC, writes registers, and reenables it.

## Dependencies
The driver depends on platform-device probing, OF matching, MMIO accessors, clock framework calls, and RTC date helpers such as `is_leap_year()` and `rtc_month_days()`.

## Integration Points
The file registers a built-in platform driver through `builtin_platform_driver()`, matching `realtek,rtd1295-rtc`. It integrates only with the RTC class time callbacks; no alarms, voltage-low ioctls, nvmem, or sysfs attributes are implemented.

## Risks
The 15-bit day counter limits representable time to a finite range after `base_year`, and out-of-range sets return `-EINVAL`. The seconds register appears shifted by one bit, so incorrect mask/shift handling would break time reads. Probe manually handles clock cleanup on registration failure, which should be preserved if converted to devm clock helpers.

## Test and Build Signals
The source should compile as a platform RTC driver with OF support and clock APIs. Runtime signals are successful probe with an enabled clock, stable repeated `read_time` calls across second rollover, rejection of years before 2014 or day counts above `0x7fff`, and correct reset path when `RTCPWR` is initially clear.
