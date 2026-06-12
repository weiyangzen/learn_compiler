# Research: sources/linux/drivers/rtc/rtc-as3722.c

## Purpose
`rtc-as3722.c` is the RTC driver for AMS AS3722 PMICs. It exposes BCD time/alarm registers, enables the PMIC RTC and alarm wake functionality, and gates the alarm IRQ explicitly through enable/disable calls.

## Important APIs And Data Structures
- `struct as3722_rtc` stores the RTC device, child device, parent AS3722 handle, alarm IRQ, and local IRQ-enable state.
- `as3722_time_to_reg()` and `as3722_reg_to_time()` convert between six BCD bytes and `struct rtc_time`.
- `as3722_rtc_ops` implements read/set time, read/set alarm, and alarm IRQ enable.
- The hardware year base is `AS3722_RTC_START_YEAR` 2000.

## Control Flow
Probe gets the parent AS3722, allocates private data, enables `AS3722_RTC_ON` and `AS3722_RTC_ALARM_WAKEUP_EN`, marks the device wake-capable, registers the RTC, obtains and requests the alarm IRQ, then disables the IRQ until an alarm is enabled.

Time reads/writes bulk-read or bulk-write six RTC registers, rejecting dates before 2000 on set. Alarm writes first disable the IRQ, write six alarm registers, and re-enable the IRQ only if requested. The IRQ handler reports `RTC_IRQF | RTC_AF` without clearing extra status in this file, relying on the PMIC IRQ layer/register behavior.

## Dependencies
- AS3722 MFD block read/write/update helpers and register definitions.
- RTC core, platform device, threaded interrupts, BCD helpers, PM wake support.

## Integration Points
- Platform child `"as3722-rtc"` from the AS3722 MFD.
- Uses `devm_rtc_device_register()` legacy allocation/registration helper.
- Suspend/resume enable or disable IRQ wake based on `device_may_wakeup()`.

## Risks
- Alarm enable state is tracked locally via `irq_enable`; mismatch with actual IRQ state can cause unbalanced enable/disable calls.
- No explicit alarm pending read is filled in `read_alarm()`.
- Time/alarm range is only checked for lower bound year 2000; upper range depends on BCD year field width.
- Probe logs the IRQ before checking if `platform_get_irq()` failed.

## Test/Build Signals
- Build requires AS3722 MFD support.
- Runtime signals include block read/write failure logs and alarm IRQ request failure.
- Tests should cover pre-2000 rejection, IRQ enable/disable balancing, alarm delivery after suspend wake, and BCD conversion round trips.
