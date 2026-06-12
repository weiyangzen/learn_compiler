# Research: sources/linux/drivers/rtc/rtc-mc13xxx.c

## Purpose
This file implements the RTC driver for Freescale MC13xxx PMICs. It exposes a day plus seconds-of-day counter as RTC time, supports alarm programming, and handles RTC reset invalidation.

## Important APIs and Data Structures
`struct mc13xxx_rtc` stores the RTC device, parent `struct mc13xxx`, and a `valid` flag. Registers `RTCTOD`, `RTCTODA`, `RTCDAY`, and `RTCDAYA` represent current seconds, alarm seconds, current days, and alarm days. `mc13xxx_rtc_ops` exposes time, alarm, and alarm IRQ enable operations.

## Control Flow
Probe gets parent PMIC state, allocates the RTC, sets range based on a 15-bit day counter, requests RTCRST and TODA IRQs under the parent lock, then registers the RTC. Reads sample day, seconds, and day again until the day value is stable. Set time temporarily invalidates the alarm seconds register, writes seconds zero, writes days, writes final seconds, restores the alarm, and marks the RTC valid. Alarm setup disables alarm matching, toggles the TODA IRQ mask, writes alarm day and seconds, and unlocks. Reset IRQ marks the RTC invalid and masks the reset IRQ.

## Dependencies
The driver depends on the MC13xxx MFD API, parent locking and IRQ helpers, platform IDs, RTC core, and day/seconds conversion helpers.

## Integration Points
It binds to platform IDs `mc13783-rtc`, `mc13892-rtc`, and `mc34708-rtc` under the generic driver name `mc13xxx-rtc`. Alarm enable uses parent PMIC IRQ mask/unmask rather than generic Linux IRQ enable calls.

## Risks
Most operations return `-ENODATA` while `valid` is false, so userspace must set time after an RTC reset event. Alarm invalidation during time set is necessary to avoid false triggers but creates a sensitive sequence under the PMIC lock. Alarm seconds values greater than or equal to one day are used as invalid sentinels. Probe error paths manually free both IRQs.

## Test and Build Signals
Build requires MC13xxx MFD and RTC support. Runtime validation should cover stable day sampling across midnight, reset IRQ invalidation, recovery after setting time, TODA alarm IRQ delivery, alarm sentinel behavior, and range maximum from the 15-bit day counter.
