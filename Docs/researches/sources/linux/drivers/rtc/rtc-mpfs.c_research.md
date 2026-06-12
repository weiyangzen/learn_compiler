# Research: sources/linux/drivers/rtc/rtc-mpfs.c

## Purpose
This driver exposes the Microchip PolarFire SoC RTC as a Linux RTC device. It handles a seconds counter, wake-capable alarm programming, reference-clock prescaling, and wake IRQ notification.

## Important APIs/Data Structures
- `struct mpfs_rtc_dev` stores the `rtc_device` and MMIO base.
- Register constants define control, mode, prescaler, alarm, compare, and datetime registers.
- `mpfs_rtc_ops` provides `.read_time`, `.set_time`, `.read_alarm`, `.set_alarm`, and `.alarm_irq_enable`.
- `mpfs_rtc_start()` and `mpfs_rtc_clear_irq()` encapsulate common control-register operations.

## Control Flow
Probe allocates the RTC state, allocates an RTC device, enables the `rtc` clock, maps MMIO, requests the wakeup IRQ, calculates and writes the prescaler from the `rtcref` clock rate, enables wakeup, configures the wake IRQ, and registers the RTC. Setting time writes lower and upper datetime words, asserts `CONTROL_UPLOAD_BIT`, polls for completion, and starts the counter. Alarm setup disables the alarm, writes split alarm seconds, bypasses compare registers with all-ones values, configures wake mode when enabled, and starts the counter.

## Dependencies
The driver depends on platform MMIO resources, clock APIs for `rtc` and `rtcref`, `read_poll_timeout()`, wake IRQ helpers, and OF compatible `microchip,mpfs-rtc`.

## Integration Points
The RTC core receives a range capped by the 43-bit alarm representation. The platform IRQ is used as the wakeup/alarm interrupt. Power-management integration is via `devm_device_init_wakeup()` and `devm_pm_set_wake_irq()`.

## Risks
The code fetches `rtcref` with `devm_clk_get()` after enabling `rtc`, so missing or wrong clock descriptions break probe. `mpfs_rtc_readalarm()` composes alarm time with `ALARM_LOWER_REG << 32` and upper bits in the low word, which is unusual relative to the time path and deserves hardware-manual confirmation. Register writes rely on posted-write flush in IRQ clear.

## Test/Build Signals
Build with platform, clock, PM wakeirq, and RTC support. Runtime tests should confirm prescaler logging, time set/read persistence, alarm wake delivery, and behavior when `rtcref` exceeds `MAX_PRESCALER_COUNT`. Suspend/resume wake should be tested with the device marked wake-capable.
