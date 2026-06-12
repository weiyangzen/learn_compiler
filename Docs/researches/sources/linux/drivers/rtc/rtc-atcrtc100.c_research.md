# Research: sources/linux/drivers/rtc/rtc-atcrtc100.c

## Purpose
`rtc-atcrtc100.c` drives the Andes ATCRTC100 RTC controller. It uses a packed day/hour/minute/second counter, supports time-of-day alarms without date fields, polls write synchronization, and integrates alarm wake IRQ cleanup through a work item.

## Important APIs And Data Structures
- `struct atcrtc_dev` stores RTC device, regmap, alarm-clear work, alarm IRQ, and desired alarm-enable state.
- `atcrtc_regmap_config` describes 32-bit MMIO registers with no cache.
- `RTC_CNT` and `RTC_ALM` use packed second/minute/hour/day fields.
- `rtc_ops` implements time, alarm, and alarm IRQ enable callbacks.

## Control Flow
Probe maps MMIO, initializes regmap, validates `RTC_ID`, gets IRQ index 1 for alarm, requests the IRQ, allocates the RTC, marks alarm feature and wake capability, assigns wake IRQ, initializes alarm-clear work, and registers the RTC.

Before writes, `atcrtc_check_write_done()` polls `RTC_STA.WRITE_DONE` to synchronize with the RTC clock domain. Time reads require `RTC_EN`, read the packed counter, convert day/hour/min/sec to seconds, and return `rtc_time`. Set time converts requested seconds to day plus time fields, writes `RTC_CNT`, waits again, and enables the RTC. Alarm reads return only hour/min/sec and `-1` for date fields. Alarm writes disable the old alarm, write packed alarm time, update `alarm_en`, and enable wake/alarm bits if requested. The IRQ handler clears status, schedules work to disable hardware alarm bits when fired, and reports `RTC_AF | RTC_IRQF`.

## Dependencies
- Regmap MMIO, bitfield, read-poll timeout, workqueue, PM wake IRQ, platform resources, and RTC core.
- OF compatible `"andestech,atcrtc100"`.

## Integration Points
- Uses `dev_pm_set_wake_irq()` for alarm wake.
- Relies on core alarm normalization because hardware alarm lacks day/month/year fields.
- The asynchronous work item clears alarm enable under `rtc_lock()` after the IRQ marks `alarm_en` false.

## Risks
- All writes depend on the `WRITE_DONE` poll; timeouts return `-EBUSY` and leave operation state uncertain.
- Alarm date fields are unsupported, so users may see normalized future dates from core rather than hardware.
- IRQ handler and work item split alarm disable, so `alarm_en` must correctly reflect the desired state.
- Probe expects the alarm at IRQ index 1, which must match the platform resource order.

## Test/Build Signals
- Build requires regmap MMIO and PM wake IRQ support.
- Runtime signals include unsupported hardware ID and write-sync failure messages.
- Tests should cover write timeout paths, set_time enabling, alarm date normalization, IRQ work clearing, wake IRQ setup, and suspend/resume wake toggling.
