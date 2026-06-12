# Research: sources/linux/drivers/rtc/rtc-lp8788.c

## Purpose
This file implements the RTC function for the TI LP8788 MFD device. It exposes RTC time, one selected alarm channel, and alarm IRQ reporting through the RTC core.

## Important APIs and Data Structures
`struct lp8788_rtc` stores the parent `struct lp8788`, registered RTC device, selected alarm index, and IRQ number. Register address arrays map alarm channel selection to the correct seconds and enable registers. `lp8788_rtc_ops` provides time, alarm, and alarm IRQ operations. Helpers convert the LP8788 weekday bit encoding to and from `struct rtc_time`.

## Control Flow
Probe obtains the LP8788 parent from the MFD parent device, chooses an alarm based on platform data or the default, registers an RTC device, enables wakeup, and tries to map/request the selected alarm IRQ. Time reads unlock and latch the RTC, then read contiguous RTC fields. Time writes validate that the year is not before 2000 and write each time field individually. Alarm reads and writes use the selected alarm register block and update the alarm enable bit. The IRQ handler reports `RTC_IRQF | RTC_AF`.

## Dependencies
This driver depends on the LP8788 MFD register helpers, the parent IRQ domain, platform resources named for the LP8788 alarm IRQ, platform data for optional alarm selection, and RTC class infrastructure.

## Integration Points
The platform driver binds to the LP8788 MFD child name `LP8788_DEV_RTC` and exposes alias `platform:lp8788-rtc`. IRQ mapping is derived from the MFD IRQ domain and the resource range, with alarm 1 using `start` and alarm 2 using `end`.

## Risks
Alarm IRQ registration is optional; timekeeping still works but alarm interrupt enable returns `-EIO` when no IRQ exists. Weekday conversion assumes a single bit is set and uses 1-based values internally. The code stores `alarm->enabled` from a raw enable bit, not normalized to a boolean in all paths. Year support is effectively 2000 onward and the code rejects earlier values.

## Test and Build Signals
Build requires LP8788 MFD headers and platform driver support. Runtime signals include successful RTC registration, correct year/month conversion around 2000, alarm channel selection from platform data, IRQ-domain mapping, and alarm notification through `rtc_update_irq()`.
