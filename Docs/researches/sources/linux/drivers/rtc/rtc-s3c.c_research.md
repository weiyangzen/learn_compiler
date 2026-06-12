# Research: sources/linux/drivers/rtc/rtc-s3c.c

## Purpose
This file implements the platform RTC driver for Samsung S3C/S3C64xx-style internal RTC blocks, including Exynos-compatible variants listed in the match table. It supports timekeeping, alarms, wakeup, and suspend/resume clock handling.

## Important APIs and Data Structures
`struct s3c_rtc` stores device, RTC, MMIO base, RTC clocks, alarm state, variant data, IRQ number, spinlock, and wake state. `struct s3c_rtc_data` provides variant hooks for IRQ handling and enable/disable behavior. `s3c_rtcops` exposes time, alarm, and alarm IRQ enable callbacks.

## Control Flow
Probe gets match data, maps the register resource, gets and prepares clocks, disables bootloader-set enable bits, re-enables/configures the RTC, initializes wakeup, allocates/registers the RTC, requests the alarm IRQ, and disables clocks for idle. Time reads enable clocks, read BCD registers, retry once if seconds are zero to avoid mid-update snapshots, disable clocks, and convert to Linux `rtc_time`. Time set converts year/month to hardware representation and writes BCD registers. Alarm set writes only fields that contain valid values, updates the alarm enable register, and delegates interrupt enable to `s3c_rtc_setaie()`.

## Dependencies
The file depends on platform devices, MMIO byte/word access, clock framework, IRQs, RTC APIs, BCD conversion, OF match data, spinlocks, and PM sleep support.

## Integration Points
`module_platform_driver(s3c_rtc_driver)` registers the platform driver. It includes `rtc-s3c.h` for register offsets and bit definitions. PM callbacks disable/enable hardware around suspend and use IRQ wake when the device may wake the system.

## Risks
Clock enable/disable nesting is nontrivial: `s3c_rtc_setaie()` may enable clocks both for register access and for keeping alarm active. The driver only supports years mapped as 2000-2099. Alarm reads leave fields decoded only when their enable bits are set, so unset fields can retain raw register values. Suspend disables the RTC block through variant hooks and must restore it on resume.

## Test and Build Signals
Runtime validation should cover probe clock acquisition for variants requiring `rtc_src`, time read retry at second zero, set/read year and month conversion, partial-field alarms, alarm IRQ delivery and wake-from-suspend, and remove-path alarm disable/clock unprepare.
