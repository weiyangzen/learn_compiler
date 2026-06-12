# Research: sources/linux/drivers/rtc/rtc-nxp-bbnsm.c

## Purpose
This driver supports the NXP i.MX93 BBNSM RTC through a parent syscon regmap. It exposes a 47-bit subsecond counter as seconds plus a timer-alarm register.

## Important APIs/Data Structures
- `struct bbnsm_rtc` stores the RTC device, syscon regmap, IRQ, and an unused clock pointer.
- Register constants cover BBNSM control, interrupt enable, events, counter low/high, and timer alarm.
- `bbnsm_read_counter()` stabilizes the split counter and converts it to seconds.
- `bbnsm_rtc_ops` provides time, alarm, and alarm IRQ enable operations.

## Control Flow
Probe allocates the RTC, obtains the parent syscon regmap, gets the IRQ, clears pending events, initializes wakeup and wake IRQ, requests a shared IRQ, sets ops/range, and registers. Time reads verify the RTC enable bits, read the split counter until stable or timeout, and convert seconds to `rtc_time`. Time writes disable the RTC, write seconds shifted into the 47-bit counter format, and re-enable the RTC. Alarm set writes seconds to `BBNSM_TA` and enables or disables alarm event/interrupt bits. IRQ handling checks the timer-alarm event, disables the alarm, clears the event, and reports `RTC_AF`.

## Dependencies
The driver depends on syscon/regmap for the parent node, platform IRQs, PM wakeirq helpers, OF compatible `nxp,imx93-bbnsm-rtc`, and RTC core APIs.

## Integration Points
Wakeup is integrated with `devm_device_init_wakeup()` and `devm_pm_set_wake_irq()`. The RTC range is `U32_MAX`, even though the hardware counter has subsecond low bits.

## Risks
`bbnsm_read_counter()` initializes `time` from `tmp` before first read and returns the previous stable value, so the exact stabilization behavior warrants review. Several `regmap_read()` calls ignore return values. `bbnsm_rtc_set_alarm()` uses `regmap_update_bits(..., TA_EN, TA_EN)` while commenting "disable the alarm", which is suspicious because the mask/value do not match the `TA_EN_MSK`/`TA_DIS` pattern.

## Test/Build Signals
Build with syscon, regmap, platform, PM wakeirq, and RTC support. Runtime tests should validate enable-bit handling, stable counter reads, time set/readback, alarm event clearing, wake IRQ setup, and error behavior when parent syscon lookup fails.
