# Research: sources/linux/drivers/rtc/rtc-ds1374.c

## Purpose
`rtc-ds1374.c` supports the Maxim/Dallas DS1374 I2C RTC. It exposes a 32-bit seconds counter as an RTC and uses the chip's countdown register either as an alarm source or, when configured, as a watchdog.

## Important APIs/Data Structures
`struct ds1374` stores the I2C client, RTC device, IRQ work item, mutex, removal flag, and optional watchdog device. `ds1374_read_rtc()` and `ds1374_write_rtc()` transfer little-endian multi-byte counter fields over SMBus block operations. `ds1374_rtc_ops` always supplies time callbacks and conditionally supplies alarm callbacks when watchdog mode is not enabled.

## Control Flow
Probe allocates state, initializes work and mutex, checks/clears status and disables alarm/watchdog counter enable, requests an IRQ if present, marks wake capability, registers the RTC with 32-bit range, and optionally registers a watchdog. Time reads/writes convert the four-byte time-of-day counter. Alarm reads combine current time and the three-byte countdown value. Alarm writes calculate a relative countdown, clamp past alarms to fire soon, disable existing alarm, write the countdown, and enable alarm interrupt mode if requested. The IRQ handler disables the line and schedules work; work clears the alarm flag, disables the alarm, reports `RTC_AF`, and re-enables the IRQ unless removing.

## Dependencies
The driver depends on I2C SMBus block operations, RTC core, workqueues, mutexes, IRQs, PM sleep wake IRQs, OF matching, and optional watchdog core when `CONFIG_RTC_DRV_DS1374_WDT` is enabled.

## Integration Points
It binds I2C id `ds1374` and OF compatible `dallas,ds1374`. In watchdog builds, module parameters `wdt_margin` and `nowayout` affect watchdog behavior and alarm RTC ops are omitted because the hardware countdown is shared.

## Risks
The alarm is relative, so setting time invalidates existing alarm meaning. Alarm and watchdog share the same hardware block; Kconfig choice changes user-visible RTC functionality. IRQ acknowledgement is deferred to workqueue context, requiring careful remove synchronization. SMBus block reads shorter than requested are treated as `-EIO`.

## Test/Build Signals
Build should cover both alarm and watchdog configurations. Runtime checks include status clear on probe, 32-bit time read/write, relative alarm scheduling and immediate-past clamping, IRQ workqueue acknowledgement, suspend/resume wake IRQ enablement, and watchdog timeout/start/stop behavior when enabled.
