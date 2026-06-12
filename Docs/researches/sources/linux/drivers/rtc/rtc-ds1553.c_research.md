# Research: sources/linux/drivers/rtc/rtc-ds1553.c

## Purpose
This file implements the Dallas DS1553 platform RTC driver. The chip combines a memory-mapped RTC register window at the end of a larger battery-backed SRAM range, optional alarm interrupt support, and nvmem exposure for the non-RTC portion.

## Important APIs and Data Structures
- `struct rtc_plat_data` holds the registered RTC, mapped I/O base, last read jiffies, IRQ state, cached alarm fields, and a spinlock.
- `ds1553_rtc_ops` exposes time, alarm, and alarm IRQ operations.
- `ds1553_rtc_update_alarm()` centralizes alarm-register programming and interrupt enable updates.
- `ds1553_nvram_read()` and `ds1553_nvram_write()` expose bytes from offset `0` through `RTC_OFFSET - 1`.

## Control Flow
Probe maps resource 0, records IRQ 0, starts the RTC if the seconds stop bit is set, warns on battery-low flag, allocates and registers the RTC, optionally requests the IRQ, and registers nvmem. Time writes assert `RTC_WRITE`, store BCD time fields, update the shared century/control register, and clear write mode. Time reads delay one millisecond when called twice in the same jiffy, assert `RTC_READ`, copy BCD values, then clear read mode. Alarm set caches the requested fields in driver state and calls `ds1553_rtc_update_alarm()`, which writes wildcard `0x80` when a field is negative or update-style matching is requested.

## Dependencies
The driver depends on platform memory resources, `readb()`/`writeb()`, Linux RTC core, jiffies/delay helpers, BCD conversion, optional interrupts, and RTC nvmem registration.

## Integration Points
The platform driver binds as `rtc-ds1553`. An IRQ enables RTC alarm functionality; without it, alarm methods return `-EINVAL` for explicit alarm access. The nvmem provider is named `ds1553_nvram` and covers only SRAM before the RTC register area.

## Risks
The cached alarm fields are initialized to zero by allocation rather than explicit invalid values, so initial read-alarm state may look like midnight/day zero until user space programs it. The same physical register is used for century and control, so write ordering is important. Continuous read handling relies on `last_jiffies` without locking. The driver does not explicitly clear the RTC alarm feature when no IRQ is present, although operations reject alarm use.

## Test/Build Signals
Build with the DS1553 RTC driver enabled and instantiate a platform device with the correct memory size. Runtime validation should check that the clock starts when the stop bit was set, battery warnings are absent or expected, `rtc-ds1553` registers, alarm interrupts report `RTC_AF` or `RTC_UF` as appropriate, and `ds1553_nvram` reads/writes the SRAM area.
