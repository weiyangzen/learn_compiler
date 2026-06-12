# Research: sources/linux/arch/m68k/bvme6000/rtc.c

## Purpose
This file exposes the BVME6000 DP8570A real-time clock as a misc RTC device. It implements userspace `RTC_RD_TIME` and `RTC_SET_TIME` ioctls, validates calendar input, and enforces single-open access.

## Important APIs/Data Structures
- `rtc_ioctl()`: handles `RTC_RD_TIME` and `RTC_SET_TIME`.
- `rtc_open()` / `rtc_release()`: use `rtc_status` to allow only one opener at a time.
- `rtc_dev`: `struct miscdevice` registered on `RTC_MINOR`.
- `days_in_mo[]`: simple month-length table used for input validation.
- `rtc_DP8570A_init()`: `module_init()` entry that only registers on `MACH_IS_BVME6000`.

## Control Flow
Module initialization checks the machine type, prints a version banner, and registers the misc device. Reads in `rtc_ioctl()` save IRQ state, force access to the RTC time registers via `msr`, sample BCD calendar fields until the seconds register is stable, restore `msr`, and copy the populated `struct rtc_time` back to userspace. Writes require `CAP_SYS_ADMIN`, copy in a `struct rtc_time`, normalize the year, validate month/day/time bounds, reject dates past 2069, then program leap-year and BCD fields under IRQ disable.

## Dependencies
The file depends on BVME RTC register definitions from `<asm/bvme6000hw.h>`, standard Linux RTC ioctl numbers and `struct rtc_time`, userspace copy helpers, and machine detection through `<asm/setup.h>`.

## Integration Points
It integrates with the kernel misc-device layer rather than the newer RTC class framework. Userspace talks to it through the traditional `/dev/rtc` interface, while platform selection is tied to BVME machine detection.

## Risks
Calendar validation is intentionally minimal and hard-codes an upper year limit before 2070. The driver manipulates raw hardware mode bits directly, so unexpected concurrent firmware access would be unsafe. Single-open semantics prevent contention but can surprise multi-process users.

## Test/Build Signals
- Built as part of BVME support and registered via `module_init()`.
- Expected runtime signals are the version banner and a successful `misc_register()` only on BVME6000 hardware.
- No self-tests exist; practical validation is successful `RTC_RD_TIME`/`RTC_SET_TIME` ioctls, correct date rollover, and enforcement of `-EBUSY` on concurrent opens.
