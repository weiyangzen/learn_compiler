# Research: sources/linux/drivers/rtc/rtc-max8925.c

## Purpose
This file implements the RTC driver for the Maxim MAX8925 PMIC. It supports RTC time, alarm0 programming, alarm IRQ reporting, and PM wake flag integration with the parent chip.

## Important APIs and Data Structures
`struct max8925_rtc_info` stores the RTC device, parent chip, RTC I2C client, device pointer, and IRQ. `tm_calc()` decodes the PMIC's BCD-like nibbles into `struct rtc_time`; `data_calc()` encodes time fields. `max8925_rtc_ops` exposes read/set time and alarm operations.

## Control Flow
Probe obtains parent chip data, requests the platform IRQ as a threaded alarm handler, stores state, enables wakeup, and registers the RTC. Time and alarm reads bulk-read eight registers and decode them. Time and alarm writes encode eight fields and bulk-write them. Alarm0 enable uses `MAX8925_ALARM0_CNTL` value `0x77`; the IRQ handler clears alarm0 enable bits except 1-second alarm and reports an RTC alarm event. Suspend/resume toggles a bit in the parent `wakeup_flag`.

## Dependencies
The driver depends on MAX8925 MFD helpers, platform IRQ resources, RTC core, PM sleep support, and parent wakeup flag semantics.

## Integration Points
It binds as platform driver `max8925-rtc` under the MAX8925 MFD. Alarm wake integration is not direct `enable_irq_wake()` here; it is mediated by the parent chip's `wakeup_flag`.

## Risks
`data_calc()` writes `tm_mon` directly rather than `tm_mon + 1`, matching the existing driver convention but worth testing against hardware expectations. The driver does not expose `.alarm_irq_enable`, so alarm enable is controlled by `set_alarm`. No explicit range is assigned. IRQ request is mandatory; failure aborts probe.

## Test and Build Signals
Build requires MAX8925 MFD and RTC support. Runtime checks should include BCD nibble encoding/decoding, alarm0 status/mask interpretation, wakeup flag changes during suspend/resume, IRQ handler alarm reporting, and correct month behavior.
