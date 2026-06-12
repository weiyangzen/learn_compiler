# Research: sources/linux/drivers/rtc/rtc-test.c

## Purpose
This file implements a synthetic RTC test driver that creates up to three platform RTC devices for exercising the RTC subsystem without hardware.

## Important APIs and Data Structures
`struct rtc_test_data` stores the RTC device, a seconds offset from real time, a timer-backed alarm, and an alarm enable flag. `pdev[MAX_RTC_TEST]` stores the generated platform devices. Two `rtc_class_ops` tables exist: device id 0 has no read/set alarm methods, while other devices expose full alarm methods.

## Control Flow
Module init registers the platform driver, allocates three `rtc-test` devices, and adds them. Probe allocates private data and RTC device, selects operations based on platform id, initializes a kernel timer, and registers the RTC. Reading time returns `ktime_get_real_seconds()` plus offset. Setting time adjusts the offset. Setting an alarm converts requested RTC time into a delta against real time plus offset, deletes any existing timer, clamps the expiration to `U32_MAX` jiffies, and adds the timer if enabled. The timer handler reports `RTC_AF`. Module exit unregisters devices and the driver.

## Dependencies
The driver depends on platform device APIs, timers, jiffies, the RTC core, and module init/exit support. It has no OF, ACPI, MMIO, IRQ, or PM hardware dependencies.

## Integration Points
It integrates directly with the RTC core as a software test device. Device id 0 is useful for testing RTCs without alarm callbacks, while ids 1 and 2 exercise alarm paths and wake-capable device setup.

## Risks
Alarm expiration is based on jiffies and clamps to `U32_MAX`, so very distant alarms do not model hardware exactly. There is no locking around alarm fields, which is acceptable for a simple test driver but not representative of concurrent hardware drivers. It uses real wall-clock time as its base, so host time changes affect behavior.

## Test and Build Signals
Build with `CONFIG_RTC_DRV_TEST` as a module or built-in. Runtime signals include three RTC devices appearing, id 0 lacking alarm read/set support, set-time offset behavior, timer-backed alarm IRQ delivery, alarm enable/disable behavior, and clean module unload.
