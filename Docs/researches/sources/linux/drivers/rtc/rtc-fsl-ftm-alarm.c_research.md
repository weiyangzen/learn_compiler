# Research: sources/linux/drivers/rtc/rtc-fsl-ftm-alarm.c

## Purpose
This file implements an RTC-class alarm driver using the NXP/Freescale FlexTimer Module. It is not a true calendar RTC; it reports current system time and provides short-range wake alarms by programming a hardware counter overflow.

## Important APIs and Data Structures
- `struct ftm_rtc` stores the RTC device, MMIO base, endianness flag, and derived alarm frequency.
- `ftm_rtc_ops` exposes `.read_time`, `.read_alarm`, `.set_alarm`, and `.alarm_irq_enable`.
- `rtc_readl()`/`rtc_writel()` abstract little- versus big-endian MMIO access.
- Counter helpers manage clock source, overflow interrupt, acknowledge erratum handling, and counter reset.

## Control Flow
Probe allocates state and RTC, maps MMIO, obtains IRQ, requests the handler, reads a `big-endian` property, derives `alarm_freq` as 32000/128 = 250 Hz, initializes wakeup and wake IRQ, registers the RTC, and stores ops. `read_time()` returns `ktime_get_real_seconds()`. `set_alarm()` converts the requested alarm to seconds, cleans the counter, computes delta cycles relative to current real time, rejects values above `0xffff`, writes `FTM_MOD` as `cycle - 1`, enables the fixed-frequency counter, and enables overflow IRQ. The IRQ handler reports `RTC_AF | RTC_IRQF`, acknowledges the overflow with the documented erratum workaround, disables IRQ, and cleans the alarm.

## Dependencies
The driver depends on platform MMIO/IRQ resources, Freescale FTM register definitions from `<linux/fsl/ftm.h>`, RTC core, system timekeeping, ACPI/OF matching, and PM wake IRQ helpers.

## Integration Points
It binds to several Layerscape OF compatibles and ACPI ID `NXP0014`. User space sees an RTC alarm device with a maximum future alarm around 262 seconds. System wake integration uses `device_init_wakeup()` and `dev_pm_set_wake_irq()`.

## Risks
Because this is not a real RTC, setting system RTC time is unsupported and reads mirror system time. Negative alarm deltas are not explicitly rejected before unsigned cycle conversion. Alarm range is short and fixed by the divider. The overflow acknowledge loop has a bounded timeout but no error return if the flag remains set.

## Test/Build Signals
Build with the FTM alarm driver and FTM register definitions. Runtime checks should verify endian selection, alarm rejection beyond 262 seconds, interrupt delivery and cleanup for in-range alarms, wake IRQ registration, and behavior for already-expired alarm requests.
