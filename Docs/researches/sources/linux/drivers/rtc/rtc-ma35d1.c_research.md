# Research: sources/linux/drivers/rtc/rtc-ma35d1.c

## Purpose
This file implements the RTC driver for Nuvoton MA35D1 hardware. It provides BCD calendar time, alarm programming, alarm IRQ delivery, initialization of the RTC block, and legacy platform suspend/resume wake handling.

## Important APIs and Data Structures
`struct ma35_rtc` stores the IRQ number, MMIO base, and RTC device. `ma35d1_rtc_ops` exposes time, alarm, and alarm IRQ enable methods. Register definitions cover initialization, time/calendar, alarm time/calendar, interrupt enable/status, clock format, and frequency adjustment.

## Control Flow
Probe maps registers, obtains and enables the DT clock, initializes the RTC with a magic code if inactive, requests the platform IRQ with `IRQF_NO_SUSPEND`, marks the device wake-capable, allocates/registers the RTC, and declares a 2000-2099 range. Time reads repeatedly sample time and calendar until both are stable, then decode BCD. Time writes encode calendar, time, and weekday registers. Alarm reads and writes use `TALM` and `CALM`, and `set_alarm` toggles the alarm interrupt enable bit. The interrupt handler clears the alarm flag and reports an RTC alarm event.

## Dependencies
The driver depends on platform MMIO and IRQ resources, a clock from OF, RTC core, BCD helpers, delays/jiffies for initialization timeout, and platform-driver suspend/resume callbacks.

## Integration Points
It binds to `nuvoton,ma35d1-rtc`. Wakeup integration uses `device_init_wakeup()` plus `enable_irq_wake()` and `disable_irq_wake()` in suspend/resume. The hardware is configured for 24-hour mode through register definitions, although probe does not explicitly rewrite the clock-format register.

## Risks
The clock obtained with `of_clk_get()` is enabled but not devm-managed or disabled on failure paths after enable. `platform_get_irq()` return value is not checked before `devm_request_irq()`. Alarm reads do not report enabled or pending state. Year handling assumes 2000-2099 by adding/subtracting 100.

## Test and Build Signals
Build requires OF, clocks, platform, and RTC support. Runtime checks should cover inactive RTC initialization timeout, stable double-read behavior, alarm IRQ clear/report flow, wake-from-suspend, and cleanup behavior when probe fails after the clock is enabled.
